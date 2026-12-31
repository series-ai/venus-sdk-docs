# Advanced Multiplayer API (BETA)

Server-authoritative building blocks for **persistent shared worlds**: long-lived rooms, seasons, a shared economy, authoritative state deltas, a turn loop, server-driven player transfers, room closes with a countdown, cross-instance PvP matchmaking, and platform room chat.

This page builds on the [Multiplayer API](MULTIPLAYER.md). Read that first — it covers the `GameRoom` lifecycle, the client `ServerRoom`, messaging, persistence, the clock, and `this.services`. Everything here is additive: the same `GameRoom` subclass and `RundotGameAPI.realtime.*` client you already use.

Reach for these when an ephemeral, per-match room isn't enough — e.g. a shared world that outlives any single session, an economy multiple players draw from, seasonal resets, or turn-based PvP.

***

## Persistent rooms (shared worlds)

A normal room is keyed by the deployed bundle version and disposed once empty. A **persistent room** is a long-lived shared world keyed by a stable, caller-supplied key — so every joiner of the same key converges on **one** authoritative instance, and that instance survives bundle/version deploys.

A persistent room **freezes** to a durable snapshot when it goes idle (no members) and **resumes deterministically** on the next join. It never runs while empty.

### Declaring a persistent room type

Set `persistent: true` on the room type in your [room-type config](MULTIPLAYER.md#room-type-config):

```json
{
  "rooms": [
    {
      "type": "globe",
      "file": "src/rooms/Globe.ts",
      "persistent": true,
      "config": { "tickInterval": 1 }
    }
  ]
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `persistent` | `boolean` | `false` | Long-lived shared world keyed by a stable `persistentKey` instead of by bundle version. Deterministic id, stable across deploys; freezes when idle, resumes on next join. |
| `persistentKeys` | `string[]` | - | Keys players may request for this type. Each entry is a literal (`"world-1"`) or a template containing `{playerId}` (`"homestead:{playerId}"`). Omit to allow any key. See [Restricting persistent keys](#restricting-persistent-keys). |
| `tickInterval` | `number` (seconds) | `0` | Cadence of the server-owned clock tick (`onTick`). Ticks fire **only while the room is warm** (has members). `0` disables the server tick. |

### Joining by key (client)

The client routes into a persistent room by passing `persistentKey` (typically derived from the current [season](#seasons)):

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const room = await RundotGameAPI.realtime.joinOrCreateRoom<WorldProtocol>('globe', {
  persistentKey: 'globe-2026-summer', // stable key → one shared instance
})
```

All players passing the same `persistentKey` for the same room type land in the same authoritative instance.

`persistentKey` must be a non-empty string of at most **256 UTF-8 bytes** when creating a new persistent room (refused with HTTP 400 `persistent_key_too_long`, and rejected early by the local dev server). Existing stored or live persistent rooms created with longer keys before this cap remain rejoinable.

### Restricting persistent keys

Without `persistentKeys`, a client may pass **any** key, and each new key starts a new world running the same room code. If your room grants rewards, a player could start a private copy of your official world and farm it. List the keys you mean to exist:

```json
{
  "rooms": [
    {
      "type": "world",
      "file": "src/rooms/World.ts",
      "persistent": true,
      "persistentKeys": ["world-1", "homestead:{playerId}"]
    }
  ]
}
```

- A literal entry (`"world-1"`) allows exactly that key.
- An entry containing `{playerId}` allows the key with `{playerId}` replaced by the **requesting player's own id**. With `"homestead:{playerId}"`, player `abc` may open `homestead:abc` and no one else's homestead.
- Any other key is refused before the player reaches a room, with the error `persistent_key_not_allowed`. `{playerId}` is the only placeholder; an entry with any other `{...}` fails your upload.
- While the platform moves a game between room hosts, a persistent, singleton, or join-by-code ticket can be refused with `game_migration_in_progress`. This refusal is temporary. Wait for `retryAfterMs` on the error, then try again.
- `persistentKeys` requires `"persistent": true`, and the list may not be empty.

This is the **Homestead pattern**: one official shared world plus one private world per player, from the same room type.

`{playerId}` is the same id your room code sees as `player.id` and the client sees as `room.playerId`, so build the key from one of those:

```typescript
// Client
const world = await RundotGameAPI.realtime.joinOrCreateRoom<WorldProtocol>('world', { persistentKey: 'world-1' })
const home = await RundotGameAPI.realtime.joinOrCreateRoom<WorldProtocol>('world', {
  persistentKey: `homestead:${world.playerId}`,
})
```

The room id carries the key (`persistent:<gameId>:<roomType>:<key>`), so room code can tell which world it is and pay out only in the official one:

```typescript
export default class World extends GameRoom<WorldProtocol> {
  private get isOfficialWorld(): boolean {
    return this.roomId.endsWith(':world-1') && this.versionTag === 'public'
  }

  protected async onGameMessage({ sender, payload }: GameMessage<WorldProtocol>) {
    if (payload.type === 'harvest' && this.isOfficialWorld) {
      await this.services.simulation.executeRecipe(sender.id, 'harvest_reward')
    }
  }
}
```

A persistent room's id does not include the release, so a test build (`private`, `review`) joining `world-1` reaches the same world as your live release. `this.versionTag` is the release that started the running instance; check it before granting anything that should only come from your live release. Only the game's owner, its editors, and share-link holders can join rooms on a non-public release.

### The server-owned clock: `onTick`

`onTick` runs on each server tick while the room is warm. Use it to advance server-authoritative timed progression — **never** rely on a client read to drive world time.

```typescript
import { GameRoom } from '@series-inc/rundot-game-sdk/mp-server'

export default class Globe extends GameRoom<WorldProtocol> {
  protected async onTick() {
    // Drive catch-up from absolute expiry timestamps, NOT a tick counter —
    // an idle room froze and skipped ticks; on resume you may need to settle
    // everything that expired while frozen, in one pass.
    await this.settleExpiredStructures(this.getServerTime())
  }
}
```

{% hint style="warning" %}
**Freeze/resume is deterministic, not continuous.** While a persistent room is idle it does not tick. On resume it does **not** replay the missed ticks one by one. Compute progression from absolute timestamps (expiry times, `startedAt + duration`) so a room that was frozen for an hour settles correctly in a single `onTick`, identically to one that ran the whole time.
{% endhint %}

Persist the world via `getPersistState()` and rehydrate it in `onRestore()` — see [Persistence](MULTIPLAYER.md#persistence). The snapshot is what a frozen room resumes from.

### Asynchronous turn-based matches (multi-day)

For turn-based matches that stretch over hours or days, use `persistent: true` rooms rather than raising in-RAM `reconnectTimeout` (> 3600s) or `idleTimeout` (> 600s):

1. **Freeze while players are away:** When both players leave, the room saves its snapshot after `idleTimeout` and frees server memory. Calling `joinOrCreateRoom(roomType, { persistentKey })` rehydrates the match deterministically on the next turn.
2. **Notify offline members across turns:** The room host persists `everMemberIds` (up to `1,000` distinct participants per room) alongside the snapshot, so `this.services.notifications.send({ recipientProfileIds: [nextPlayerId], template: 'your-turn', sourceType: 'room_turn', notificationKey: 'turn_4', ... })` works even after `reconnectTimeout` expires and across freeze/resume cycles.
3. **Cold friend challenges:** To invite a player **before** they have ever joined the room, call `RundotGameAPI.realtime.invitePlayers(room.roomId, [friendProfileId], { ... })` from the client. Tapping the invite routes the friend back via the host-verified `roomDestination` (`persistentKey` or `roomCode`). Once they join, they are recorded in `everMemberIds` for future server-side notifications and [`this.services.leaderboard.submitScore(...)`](MULTIPLAYER.md#leaderboard).

### Backing up and resetting a world

The CLI downloads and deletes what your rooms store (see [Multiplayer rooms](../cli-reference.md#multiplayer-rooms)):

```bash
rundot rooms state list                                            # every stored world: key or version, last save, live
rundot rooms state get --type world --key world-1 -o world-1.json  # one world's saved state, decoded, as JSON
rundot rooms state delete --type world --key world-1               # reset it: the next join starts with no saved state
rundot rooms state delete --type lobby --stale                     # old singleton saves no release serves any more
rundot rooms db get --all -o db.ndjson                             # the game database (this.services.db), one entry per line
```

- **Back up before a risky deploy**, above all one that changes what `onRestore()` accepts. A live room's download is only as fresh as its last save, so run `rundot rooms save --type <type> --key <key>` first. A database export is a series of reads, not a snapshot. There's no upload or restore yet.
- **Reset a corrupted world** with `rundot rooms kill --type <type> --key <key>`, then `rundot rooms state delete` with the same type and key. The delete refuses a room that's running, and nothing is deleted. If the kill's final save fails, the delete works within 30 seconds.
- **Kill then delete only resets a world nobody rejoins in between.** If your client rejoins the same `persistentKey` when the room ends with `'lost'`, the room is hosted again from the kill's save, and the delete keeps being refused. Take players out first (`rundot rooms close`), or ship your own reset in room code.
- **Singleton saves pile up.** A singleton room's save is per bundle version, so every deploy starts a new one. `--stale` deletes the versions no release serves (a version still tagged for a rollback is kept) whose room isn't running.
- Database deletes (`rundot rooms db delete <key>...` or `--prefix <p>`) are unconditional: a room writing the same key at the same time can recreate it.

***

## Seasons

`SeasonSchedule` is a game-agnostic schedule of time-windowed **seasons**. It is the single source of truth for season logic: which seasons are live now, which one is "current", whether a given season key may still be joined, and the persistent-room key to use for a season. The same primitive enforces seasons authoritatively on the server (inside a `GameRoom`) and can be evaluated client-side for UI (countdowns, "season ends in…").

```typescript
import { SeasonSchedule } from '@series-inc/rundot-game-sdk/mp-server'
```

### Defining a schedule

Declare seasons explicitly, or generate a recurring schedule:

```typescript
// Explicit
const schedule = new SeasonSchedule([
  { key: 'season-1', startsAt: 1_700_000_000_000, endsAt: 1_702_592_000_000 },
  { key: 'season-2', startsAt: 1_702_592_000_000 }, // open-ended (no endsAt)
])

// Recurring: 8 back-to-back 30-day seasons with a 1-day preview overlap
const recurring = SeasonSchedule.recurring({
  anchorMs: Date.UTC(2026, 0, 1),
  durationMs: 30 * 24 * 60 * 60 * 1000,
  count: 8,
  overlapMs: 24 * 60 * 60 * 1000,
  key: (n) => `globe-${2026 + n}`,
})
```

`SeasonDefinition` fields:

| Field | Type | Description |
|---|---|---|
| `key` | `string` | Stable, unique key. Derives the persistent-room id key — **never reuse a key**. The constructor throws on a duplicate. |
| `startsAt` | `number` | Inclusive start, epoch ms. |
| `endsAt` | `number` (optional) | Exclusive end, epoch ms. Omit for an open-ended (never-expiring) season. Must be after `startsAt` or the constructor throws. |

`SeasonSchedule.recurring(opts)` options: `anchorMs` (when season 0 begins), `durationMs` (length of each, must be `> 0`), `count`, optional `key(n)` (defaults to `season-${n}`), and optional `overlapMs` (each season after the first starts this much earlier than the previous ends, creating a preview/grace window where both are active; defaults to `0`).

### Resolving the current season and room key

```typescript
const now = Date.now()

// The single current season (the newest active one when windows overlap).
// Throws if NO season is active — a player must always resolve to a concrete
// season (fail fast, no silent fallback).
const season = schedule.currentSeason(now)

// Route a client join into the season's persistent world:
const room = await RundotGameAPI.realtime.joinOrCreateRoom('globe', {
  persistentKey: schedule.roomKey(season.key),
})
```

| Method | Returns | Description |
|---|---|---|
| `all()` | `readonly SeasonDefinition[]` | All declared seasons, ordered by start. |
| `activeSeasons(nowMs)` | `SeasonDefinition[]` | Seasons live at `nowMs` (`startsAt <= now < endsAt`). Multiple if windows overlap. |
| `activeSeasonKeys(nowMs)` | `string[]` | Active season keys at `nowMs`. |
| `currentSeason(nowMs)` | `SeasonDefinition` | The active season with the latest start. **Throws** when none is active. |
| `isActive(seasonKey, nowMs)` | `boolean` | Whether `seasonKey` is declared and live at `nowMs` — the **join gate**. |
| `roomKey(seasonKey)` | `string` | The persistent-room id key for a season (fed into `persistentKey`). |

Use `isActive` server-side as the authoritative join gate (reject joins for an expired season), and `currentSeason` / `roomKey` to mint the right `persistentKey`.

***

## Authoritative world deltas

For shared worlds, broadcast server-computed **deltas** instead of full state. `this.broadcastDelta(delta)` pushes a delta to the room's current members; because it originates from authoritative server state (never client input), a client can't forge a shared outcome.

```typescript
export default class Globe extends GameRoom<WorldProtocol> {
  private applyAndBroadcast(change: WorldChange) {
    this.applyToWorld(change) // mutate authoritative state first
    const { sent, bytes } = this.broadcastDelta(change)
    if (sent === 'resync') this.log.warn('delta too large, asked clients to resync', { bytes })
  }
}
```

The room server drops a broadcast frame over `MAX_BROADCAST_BYTES` (1,114,112 bytes, measured on the whole frame). A delta that would exceed it is **never chunked or silently dropped** — the server instead broadcasts a lightweight **resync** signal telling members to re-pull authoritative state.

```typescript
import { MAX_BROADCAST_BYTES } from '@series-inc/rundot-game-sdk/mp-server'
```

| | |
|---|---|
| Signature | `broadcastDelta(delta: unknown, opts?: { deltaType?: string; resyncType?: string }): { sent: 'delta' \| 'resync'; bytes: number }` |
| Default `deltaType` | `'world:delta'` |
| Default `resyncType` | `'world:resync'` |
| Returns | `sent` (the branch taken) and `bytes` (measured wire-frame size) so callers/tests can assert behavior. |

### Client side

Handle deltas and resync requests via convenience events on `room.on()` — no need to match on the raw message type:

```typescript
room.on({
  onDelta(delta) {
    applyDeltaToLocalView(delta)
  },
  onResync(reason) {
    // A delta exceeded the frame cap or state diverged — refetch full state.
    refetchWorldState()
  },
})
```

***

## Shared economy

`this.services.economy` provides server-authoritative, finite **shared pools** — e.g. a limited supply of a resource that all players in a world draw from. Pools are scoped to the calling room/world (the platform namespaces them by `roomId`), so a room can only touch its own pools; for a persistent season room that makes them per-season by construction.

All calls originate from the authoritative `GameRoom` worker, never from client input, so a client cannot forge an economic outcome. Settlement **never over-allocates** a finite pool, and concurrent contributions never lose updates.

```typescript
async onGameMessage(message: GameMessage<WorldProtocol>) {
  if (message.payload.type === 'harvest') {
    const result = await this.services.economy.claim('summer-ore', message.payload.amount, {
      allowPartial: true,
    })
    // result.granted may be < requested if the pool is nearly drained
    this.sendTo(message.sender.id, { type: 'harvested', granted: result.granted })
    this.broadcastDelta({ pool: 'summer-ore', remaining: result.remaining })
  }
}
```

| Method | Signature | Description |
|---|---|---|
| `claim` | `claim(poolId, amount, opts?: { allowPartial?: boolean }): Promise<EconomyClaimResult>` | Claim up to `amount` from a finite pool. `allowPartial` (default `true`) grants `min(amount, remaining)`; `false` is all-or-nothing. |
| `contribute` | `contribute(poolId, amount): Promise<{ remaining: number }>` | Add `amount` to a pool (replenish / contribute). |
| `remaining` | `remaining(poolId): Promise<number>` | Current remaining quantity of a pool. |

`EconomyClaimResult` is `{ granted: number; remaining: number }` — `granted` is how much was actually allocated (`0 ≤ granted ≤ requested`), `remaining` is the pool quantity after the operation.

{% hint style="warning" %}
**Calling again is a new operation.** The platform tags each call with its own request id, so a single call is never applied twice. If you call `claim` or `contribute` again, though, for example after a `TIMEOUT`, that's a second operation, even though the first may already have been applied. Before retrying, read `remaining` to see whether the first call went through.
{% endhint %}

Economy calls fail fast with a `ServiceError` like every other `this.services.*` call — see [services error handling](MULTIPLAYER.md#platform-services-in-your-gameroom).

***

## Cross-season meta grants

`this.services.simulation.grantMeta(playerId, entityId, amount)` authoritatively grants a `meta`-tagged (cross-season, player-global) entity to a current member's simulation. Use it for season-end permanence awards — e.g. a `commander_vp` trophy that persists after the season's world resets.

```typescript
async onSeasonEnd(winnerId: string) {
  await this.services.simulation.grantMeta(winnerId, 'commander_vp', 1)
}
```

The platform **rejects** the call for a non-member, and **rejects** entities that are not `meta`-tagged (a season-scoped entity must be earned in-season, not granted globally). Like economy claims, a single call is applied at most once, but calling `grantMeta` again is a new grant. If a call fails with `TIMEOUT`, the grant may already have landed. To make a retry safe, pass your own key; a repeat with the same key grants nothing and resolves like the first call:

```typescript
await this.services.simulation.grantMeta(winnerId, 'commander_vp', 1, {
  idempotencyKey: `season:${seasonId}:winner`,
})
```

The key is scoped to your game + that player, so the same season-winner award can't be granted twice even from two different rooms. See [retry-safe rewards](MULTIPLAYER.md#retry-safe-rewards-idempotencykey) for the full rules.

This sits alongside the other [simulation methods](MULTIPLAYER.md#simulation) (`getState`, `executeRecipe`, `getActiveRuns`, `getAvailableRecipes`).

***

## Turn loop

`TurnManager` is a reusable, server-authoritative turn loop: it owns the turn order, the current turn, and move validation/advance. It's pure logic (no I/O) — your `GameRoom` instantiates one and drives it from `onGameMessage`, then broadcasts the result.

```typescript
import { GameRoom, TurnManager, TurnError } from '@series-inc/rundot-game-sdk/mp-server'
import type { Player, GameMessage } from '@series-inc/rundot-game-sdk/mp-server'

export default class Duel extends GameRoom<DuelProtocol> {
  private turns = new TurnManager()

  onPlayerJoin(player: Player) {
    this.turns.addPlayer(player.id)
  }

  onGameMessage(message: GameMessage<DuelProtocol>) {
    if (message.payload.type !== 'play') return
    try {
      const nextPlayerId = this.turns.submitTurn(message.sender.id) // validate + advance
      this.applyMove(message.sender.id, message.payload)
      this.broadcast({ type: 'turn', current: nextPlayerId, turn: this.turns.turn })
    } catch (err) {
      if (err instanceof TurnError && err.code === 'NOT_YOUR_TURN') {
        this.sendTo(message.sender.id, { type: 'rejected', reason: 'Not your turn' })
        return
      }
      throw err
    }
  }

  onPlayerLeave(player: Player) {
    this.turns.removePlayer(player.id) // advances if the leaver was current
  }
}
```

| Member | Description |
|---|---|
| `new TurnManager(order?, startIndex?)` | Construct with an initial player order. Throws `TurnError('EMPTY_ORDER')` if `startIndex` is out of range. |
| `currentPlayerId` | The player whose turn it is, or `null` when the order is empty. |
| `turn` | Count of turns advanced so far (`0` before the first move completes). Useful for round detection. |
| `players` | The current turn order (readonly). |
| `isCurrentTurn(playerId)` | Whether it's that player's turn. |
| `assertTurn(playerId)` | Throw `TurnError` unless it's `playerId`'s turn. Does not advance. |
| `submitTurn(playerId)` | Validate it's `playerId`'s turn, advance, and return the new current player id. Throws (no state change) on an out-of-turn or unknown player. |
| `advance()` | Advance without validation (e.g. a timeout/skip). Returns the new current player id. |
| `addPlayer(playerId)` / `removePlayer(playerId)` | Mutate the order. Removing the current player advances to the next; other removals keep the pointer on the same logical player. |
| `snapshot()` / `TurnManager.restore(snapshot)` | Serialize and rehydrate, so a [persistent room](#persistent-rooms-shared-worlds) survives freeze + resume. |

`TurnError` carries a `code` of `'NOT_YOUR_TURN'`, `'NOT_IN_GAME'`, or `'EMPTY_ORDER'`.

To persist the turn loop across crash recovery / freeze, include `this.turns.snapshot()` in `getPersistState()` and restore with `TurnManager.restore(...)` in `onRestore()`.

***

## Server-driven player transfer

The server can move a player from one room to another (the `move_player` simulation effect / world-graph traversal). The player's **socket stays open** and is re-pointed at the destination room; the client is told via the `onMoved` event.

```typescript
room.on({
  onMoved(roomId) {
    // The same connection now serves `roomId`. room.roomCode has updated to match,
    // and a later reconnect resumes the destination. Refetch state for the new room.
    refetchWorldState()
  },
})
```

The game's job on `onMoved` is to **refetch authoritative state** for the destination room. The transfer itself (roster move, socket rebind, reconnection retargeting) is handled by the platform.

***

## Room closes

You can **close** your game's rooms with [`rundot rooms close`](../cli-reference.md#multiplayer-rooms), for example to move players onto a new server bundle after a deploy, and RUN.game staff can close them too. A close happens at once or after a countdown of up to 15 minutes, and can be cancelled before its countdown ends. A close only ends the room: nothing starts it again until a player joins.

The platform delivers the deadline, not a message. Your game writes and localizes what players see ("Server closing in 30s").

To try a close while you develop, close a room on the local room server; see [On the local room server](MULTIPLAYER.md#on-the-local-room-server).

### Client side

```typescript
room.on({
  onCloseScheduled({ closeAt, remainingMs }) {
    // closeAt is epoch ms on this device's clock; count down to it.
    showCloseCountdown(closeAt)
  },
  onCloseCancelled(reason) {
    // 'cancelled' (staff called it off) or 'save_failed' (the room couldn't save, so it keeps running)
    hideCloseCountdown()
  },
  onEnded({ reason }) {
    // 'closed' for a close. The room won't reconnect; onDisconnect fires right after.
    showRoomEnded(reason)
  },
})

// A notice can arrive right after the join, before your handlers are registered.
if (room.pendingClose) showCloseCountdown(room.pendingClose.closeAt)
```

| Member | Signature | Description |
|---|---|---|
| `onCloseScheduled` | `(close: { closeAt: number; remainingMs: number }) => void` | A close was scheduled. `closeAt` is computed on the device clock from the time left, so a wrong device clock doesn't skew it. Fires once per close. |
| `onCloseCancelled` | `(reason: 'cancelled' \| 'save_failed') => void` | The close was called off and the room keeps running. If it was called off while the player was reconnecting, this fires with `'cancelled'` when they're back, whatever the reason. It also fires with `'cancelled'` after `onMoved` when the player is moved out of a room that was counting down. |
| `onEnded` | `(ending: RoomEnding) => void` | This player's session in the room ended (`{ reason: 'closed' \| 'lost', detail?, closeCode?, attempts? }`). `reason` is `'closed'` for a scheduled/admin close or `'lost'` otherwise; `detail` narrows the cause (`'closed' \| 'ended' \| 'room-refused' \| 'reconnect-exhausted' \| 'socket-failed'`; a server `room:ended` gives `'closed'` or `'ended'`), `closeCode` carries the WebSocket close code when closed at the socket layer, and `attempts` carries resume attempt count on `'reconnect-exhausted'`. Fires once; the client doesn't try to reconnect. See [When a room ends](#when-a-room-ends) for `'lost'`. |
| `room.pendingClose` | `{ closeAt: number } \| null` | The scheduled close, for UI that mounts after `onCloseScheduled` fired. `null` once the close is cancelled or the room ends. |

`onDisconnect` still fires after `onEnded`, so a game that only handles `onDisconnect` ends cleanly. If you show your own screen in `onEnded`, skip the connection-lost UI in the `onDisconnect` that follows.

Players who join by code or `persistentKey`, or reconnect, during a countdown still enter the room, and get the notice right after joining. `joinOrCreateRoom` skips a room with a close scheduled, except a singleton room, since it's the only room of its type.

### Server side

`GameRoom` has two optional hooks for a countdown, and `onDispose` receives the reason the room ends:

```typescript
import { GameRoom, type RoomDisposeReason } from '@series-inc/rundot-game-sdk/mp-server'

export default class Arena extends GameRoom<ArenaProtocol> {
  protected onCloseScheduled(remainingMs: number) {
    // Wrap up: end the round early, save, or broadcast your own message.
    this.endRoundIn(remainingMs)
  }

  protected onCloseCancelled() {
    this.resumeNormalRounds()
  }

  protected onDispose(reason: RoomDisposeReason) {
    if (reason === 'close') this.log.info('Closed by staff')
  }
}
```

| Hook | When it's called |
|---|---|
| `onCloseScheduled(remainingMs)` | A close was scheduled. The room ends in `remainingMs` (`0` means now). |
| `onCloseCancelled()` | The close was called off, by staff or because the room's save failed. |
| `onDispose(reason)` | The room is about to be disposed. `reason` is `'close'`, `'idle'`, `'server_shutdown'`, `'lease_lost'`, `'dispose_failure'`, or `'unknown'` when the platform doesn't report one. A zero-argument `onDispose()` still works. |

### What each room kind keeps

| Room kind | On close |
|---|---|
| Persistent and singleton | Saved first, then closed. The next join resumes the same world. If the save fails, the close is cancelled: players get `onCloseCancelled('save_failed')` and the room keeps running. |
| Standard and match | Closed. The room never comes back under the same id, so players have to join a new one. |

### When a room ends

A dropped connection only ever resumes the player's seat in the same room. When it can't, the client doesn't join another room in its place: it fires `onEnded` once, then `onDisconnect`. Your game state still describes the room the player was in, so a silent move to a new room would leave it wrong.

| `reason` | What happened | What to do |
|---|---|---|
| `'closed'` | The room was closed on purpose while the player was in it: staff or the creator closed it, or a deploy moved it to the new version. | Join again. |
| `'lost'` | Anything else: the room ended or was closed while the player was away (it idled out, was closed, or its server restarted or crashed); the creator killed it (`rundot rooms kill`); it runs on without this player (their reconnect window ran out, or they were moved or removed, by room code or by the creator with `rundot rooms kick`); the server couldn't be reached again; or the connection came back to a server that isn't running the room. | Join again, by code or `persistentKey` if you want the same room. |

Joining again is up to the game, with the same call it used the first time. A persistent or singleton room comes back with its saved world. A standard or match room is a new room, so its players have to regroup or re-queue.

When the room refuses the player for good, the server closes its connection with code 4003, and the client ends as `'lost'` at once, with no resume attempt: the room refused its join, or a deterministic room cannot catch up a reloaded client in its seat. The client gets the reason in `onError` first (`history-unavailable` in the second case).

If the client can't reach the server again within about two minutes, the session ends as `'lost'`. A room server older than this SDK hands out no resume key, so against one a dropped connection ends the session as `'lost'` at once.

### Creator kicks and locks

The game's creator can act on one live room from the CLI without ending it: `rundot rooms kick` removes one player, and `rundot rooms lock` / `rundot rooms unlock` stop and restart new joins. See the [CLI reference](../cli-reference.md). Room code needs no change to handle either, but two things it sees can now come from the creator:

- **`onPlayerLeave(player, 'kick')`** fires for a creator's kick exactly as for your own `kick()`. The player's client gets the creator's reason text in `onError`, then `onReconnecting`, then `onEnded({ reason: 'lost' })`. A plain kick lets the player join again. A kick with `--block` refuses that player's every later join of the room, with `KICKED`, until the room ends; a persistent or singleton room that is hosted again lets them back in.
- **`ROOM_LOCKED`** on a join can come from a creator's lock that your room code doesn't see: `room.locked` and the clients' lock events stay your room code's own lock, and your `unlock()` doesn't lift the creator's. While it's set, matchmaking passes over the room and a `move_player` into it is refused. Players already in the room stay, and away players can come back. The lock ends with `rundot rooms unlock` or when the room ends; a room hosted again starts unlocked. Handle `ROOM_LOCKED` the same way whichever lock caused it.

### Older SDK versions

Games built on an SDK without these events don't see the countdown. At the close they try to reconnect, are refused each time, and reach `onDisconnect` after their reconnect attempts run out, which shows the game's normal connection-lost UI. Rebuild on the current SDK to get the countdown and an immediate `onEnded`.

***

## PvP matchmaking

`RundotGameAPI.realtime.matchmakeRoom(type, opts?)` is **cross-instance, transactional** matchmaking: it pairs you with another player and joins you both into a single server-minted room — even when the two players land on different server instances. Prefer it over [`joinOrCreateRoom`](MULTIPLAYER.md#creating-and-joining-rooms) for competitive PvP, where `joinOrCreateRoom`'s single-attempt, instance-local pairing can leave two players in separate rooms.

```typescript
const room = await RundotGameAPI.realtime.matchmakeRoom<DuelProtocol>('ranked-1v1', {
  criteria: { mode: 'ranked', region: 'us' }, // only pair players who agree on these
  matchmakeTimeoutMs: 120_000,                // reject if no opponent in time (default 120s)
  pollIntervalMs: 1_000,                      // poll cadence while waiting (default 1s)
  signal: controller.signal,                  // optional AbortSignal to cancel while queuing
})
```

The returned promise **stays pending while you wait for an opponent**, then resolves to the joined `ServerRoom` once paired (or rejects after `matchmakeTimeoutMs`). Show a "finding opponent…" UI while it's pending.

`MatchmakeOptions`:

| Option | Type | Default | Description |
|---|---|---|---|
| `criteria` | `Record<string, string \| number>` | — | Equality constraints. Two players pair only when every key matches. Omit to pair with anyone in the pool. |
| `matchmakeTimeoutMs` | `number` | `120000` | How long to wait for an opponent before rejecting. |
| `pollIntervalMs` | `number` | `1000` | How often to poll the pool while waiting. |
| `signal` | `AbortSignal` | — | Optional abort signal. Aborting cancels matchmaking (`matchmaking:cancel`) and rejects with the signal's reason. |

{% hint style="info" %}
Matchmaking always produces a 2-player, server-owned match room. `createOptions` (maxPlayers/isPrivate/metadata) and `persistentKey` are intentionally **not** accepted — landing on a deterministic persistent (season/world) room is done via `joinOrCreateRoom(type, { persistentKey })`, not matchmaking.
{% endhint %}

***

## Room chat

Platform room chat is a first-class, member-gated, persisted alternative to rolling your own chat in `GameRoom` state. The server authorizes each message against the live roster, persists it, rate-limits per sender, and fans it out to all members (including the sender).

```typescript
const room = await RundotGameAPI.realtime.joinOrCreateRoom<MyProtocol>('lobby')

room.on({
  onChat(message) {
    appendChat(message.senderName ?? message.senderId, message.text)
  },
  onChatHistory(messages) {
    renderChatHistory(messages)
  },
})

// Send a chat message — delivered back to all members (incl. you) via onChat
room.sendChat('gg!')

// Request recent history — reply arrives on onChatHistory
room.fetchChatHistory(50)
```

| Member | Signature | Description |
|---|---|---|
| `room.sendChat` | `sendChat(text: string): void` | Send a chat message. The server authorizes against the live roster, persists it, and delivers it to all members via `onChat`. |
| `room.fetchChatHistory` | `fetchChatHistory(limit?: number): void` | Request recent history; the reply arrives via `onChatHistory`. |
| `onChat` | `(message: ChatMessageData) => void` | A chat message was delivered to a current member. |
| `onChatHistory` | `(messages: ChatMessageData[]) => void` | Reply to `fetchChatHistory`. |

`ChatMessageData`:

| Field | Type | Description |
|---|---|---|
| `id` | `string` | Message id. |
| `roomId` | `string` | Room the message belongs to. |
| `senderId` | `string` | Sender's profile id. |
| `senderName` | `string` (optional) | Sender display name, if known. |
| `text` | `string` | Message body. |
| `ts` | `number` | Send time, epoch ms. |

{% hint style="info" %}
**Platform chat vs. DIY chat.** Use platform chat (`room.sendChat`) when you want member-gated, persisted, rate-limited chat for free. If you need game-specific message shapes or custom moderation, the [DIY chat-in-GameRoom pattern](MULTIPLAYER.md#chat--message-history) still works — hold history in room state and broadcast it yourself.
{% endhint %}

## The server sandbox: available globals

Your `GameRoom` code runs on the server inside a **bare V8 isolate** — not Node and not a browser. Most globals you might reach for do not exist there:

- **Absent:** `process`, `Buffer`, `global`, `__dirname`/`__filename`, `fetch`, `XMLHttpRequest`, `WebSocket`, `setImmediate`, `window`, `document`, `navigator`, `performance`, `WebAssembly`, `SharedArrayBuffer`, Node built-in modules (`fs`, `http`, `crypto` as a module, …), and browser storage (`localStorage`, …).
- **Available:** the standard JavaScript language (`Object`, `Array`, `Map`, `Set`, `Promise`, `JSON`, `Math`, `Date`, typed arrays, `RegExp`, `BigInt`, …), plus `URL`, `URLSearchParams`, `TextEncoder`/`TextDecoder`, `structuredClone`, `queueMicrotask`, `crypto` (as a global: `crypto.randomUUID()`, `crypto.getRandomValues()`), `console`, and `setTimeout`/`setInterval`/`clearTimeout`/`clearInterval`.

Reach the outside world through the **platform services** passed to your room and the **GameRoom APIs**, never host globals. For persistence use `persist`/`onRestore`; for timing use the room clock; for randomness use `crypto`.

The SDK build enforces this: `vite build` **fails** (and `vite dev` **warns**) when a room file references a global the sandbox lacks, so you catch it locally instead of as a runtime crash in production. Your own variables, imports, methods and types may reuse those names; only a real reference to the missing global is flagged. Code shared with the client can check `typeof window !== 'undefined'` first: a file with that check is not flagged for `window`. If you genuinely need to keep a flagged line, add `// @rundot-ignore-global` on it — but a reference the sandbox can't satisfy will still throw for every player at runtime.
