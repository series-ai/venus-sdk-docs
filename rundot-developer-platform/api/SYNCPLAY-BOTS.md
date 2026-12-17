# Syncplay: Bots & AI

Bots occupy ordinary player slots in Syncplay. The authority produces their
inputs using installed Kinetix mechanics, so every peer receives the same
confirmed input history and rollback, late join, replay, and reconnect treat bot
and human eras identically.

Bot gameplay must be declared in the Kinetix project as data. A game repository
does not ship a bot callback, reducer, or clock-driven AI loop.

This example compiles a bot declaration. Compilation validates and orders the
asset data. It does not install the bot into a live room.

<!-- syncplay-example: bot-document -->
```typescript
import {
  compileDeterministicBotDocument,
  type DeterministicBotDocument,
} from '@series-inc/rundot-syncplay';

const document: DeterministicBotDocument = {
  id: 'arena-guard',
  version: 1,
  blackboard: [{ key: 'enemyNear', value: false }],
  hfsm: {
    initialState: 'idle',
    states: [
      { id: 'idle', action: 'scan' },
      { id: 'attack', action: 'fire' },
    ],
    transitions: [{ from: 'idle', to: 'attack', whenKey: 'enemyNear', equals: true }],
  },
};
const compiled = compileDeterministicBotDocument(document);
const repeated = compileDeterministicBotDocument(document);
if (compiled.hash !== repeated.hash || compiled.bytes !== repeated.bytes) {
  throw new Error('Bot compilation changed for the same declaration');
}
if (compiled.debugMetadata.stateCount !== 2) {
  throw new Error('The compiled bot is missing a declared state');
}
```

Installation is not yet a public API. `compileDeterministicBotDocument` only
validates and orders the declaration. No exported function accepts a
`CompiledDeterministicBotDocument` and adds it to a room or to a profile. The
host application owns that step today. A "selected mechanic profile" is
therefore the host's installed Kinetix profile, not an SDK call you can make.

Keep the bot's blackboard, random stream state, and behavior memory in captured
simulation state. The installed runtime adapter binds existing simulation
ownership with `captureState`, `restoreState`, `frameOf`, and `step`. It does
not construct state through a `createState` option. See the executable
[physics runtime example](SYNCPLAY-PHYSICS.md) for the adapter lifecycle.

A bot declaration may reference only mechanics that the installed profile
contains. Evaluation order, tie-breaking, frame cadence, and RNG stream names
are part of that installed mechanic's deterministic contract.

The room records occupied human slots independently from substituted or bot
input. When a human drops into a bot-controlled slot, the transition happens on
a confirmed tick. A late joiner replays the bot era followed by the human era
from the same input log.

Use read-only Kinetix inspection data for debugging and presentation. Never put
render objects, wall-clock timers, browser randomness, or network reads into the
authoritative bot declaration.

For a random decision, use the installed mechanic's named RNG streams instead of
browser randomness. Each stream is seeded from simulation state, and its state
is captured and restored with the rest of the simulation. Rollback, replay, and
late join then reproduce the same draws.

## Room Bot Profiles & Staggered Seat Cadence (`fillPolicy.seats.bots`)

A deterministic room can declare reusable bot profiles and a staggered AI
evaluation cadence in `rooms.config.json` under `fillPolicy.seats.bots`:

- `profiles`: map of profile ID → `{ documentId, role?, difficulty?, weight? }`
  (`difficulty`: `'easy' | 'normal' | 'hard' | 'veteran'`, `weight`: integer
  `1..1000`, default `1`).
- `defaultProfile`: optional fallback profile ID (must exist in `profiles`).
- `aiCadenceTicks`: optional integer `1..60` (default `1`) specifying how often
  each bot seat re-evaluates its compiled bot document; seats are staggered
  round-robin by `(frame + slot) % aiCadenceTicks === 0` while emitting their
  last deterministic cached input on intermediate ticks.

At runtime, pass the parsed `fillPolicy.botRuntime` (from
`parseSyncplayFillPolicy` exported by `@series-inc/rundot-syncplay/node`, or
supply `profiles`/`defaultProfile`/`aiCadenceTicks` directly) and compiled
`CompiledDeterministicBotDocument`s to `createDeterministicBotSeatRunner` /
`stepDeterministicBotSeatRunner` from `@series-inc/rundot-syncplay` to drive
bot-occupied seats from `SyncplayStepContext.seats`, preserve rollback
bit-identity, and handle human takeover handoffs cleanly.

## Team and Squad Seat Layout (`fillPolicy.seats.layout`)

A room can divide its slots into teams and squads. The room then puts each
staged lobby into one squad block of one team, and puts direct joins on the
team with the fewest players. This example is for a room with `playerCount: 8`:

```json
"fillPolicy": {
  "admission": "both",
  "seats": {
    "vacancies": { "kind": "recycle", "holdSeconds": 45 },
    "bots": { "initialSlots": [1, 2, 3, 4, 5, 6, 7], "onHumanLeave": "bot", "takeover": "open" },
    "layout": { "teams": 2, "squadSize": 4, "teamChoice": "balanced", "whenFull": "replace-bots" }
  }
}
```

- `teams`: positive integer. It must divide `playerCount`. The team size is
  `playerCount / teams`.
- `squadSize`: positive integer. It must divide the team size.
- `keepSquadTogether`: boolean, default `true`. When `true`, a lobby of `N`
  members takes `ceil(N / squadSize)` consecutive squads. When `false`, the
  block is the full team.
- `teamChoice`: `'balanced'` (default) or `'lobby'`. With `'balanced'`, the room
  chooses the team. With `'lobby'`, `createStagedLobby({ team })` names it.
- `whenFull`: `'replace-bots'` (default) or `'refuse'`. With `'replace-bots'`, a
  lobby can take bot slots when no empty slots are free. With `'refuse'`, it can
  take only empty slots.

Slot `s` is on team `floor(s / teamSize)` and in squad
`floor((s % teamSize) / squadSize)`. Team labels are `team-0`, `team-1`, and so
on. The label of a player always comes from the slot. If you also set
`fillPolicy.teams`, its `count` and `size` must agree with the layout. Use the
exported `teamOfSlot`, `squadOfSlot`, and `teamIdOfSlot` from
`@series-inc/rundot-syncplay` to read the geometry in game code.

The room puts teams in order of load (humans plus reserved slots, then team
index). It then tries four passes, in this order, and takes the first block
that fits:

1. A block with no human and no reservation, using empty slots.
2. Any block, using empty slots.
3. A block with no human and no reservation, using empty or bot slots
   (`'replace-bots'` only).
4. Any block, using empty or bot slots (`'replace-bots'` only).

In each team, the four passes first skip the slots that a former player can
rejoin (the hold of that player expired, and a rejoin record keeps the slot for
them). The passes use such a slot only when no other block of the team fits. A
lobby that takes such a slot ends the rejoin record, and that player then joins
like a new player. A room without a layout also gives these slots last.

A direct join tries the team with the lowest load first, and then any team. A
returning player (a held seat or a rejoin record) keeps the original seat. The
local dev server gives a joined player the same team label as the room server.

A layout needs `admission` `'staged'` or `'both'`, or no `admission`. An
explicit `'direct'` fails the parse with `fill-policy.invalid-layout`. Each
other rule above fails with the same code.
