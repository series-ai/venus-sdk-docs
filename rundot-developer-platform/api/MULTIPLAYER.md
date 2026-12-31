# Multiplayer API (BETA)

Server-authoritative real-time multiplayer rooms. Game logic runs on the server in a `GameRoom` class; clients connect via `ServerRoom` to exchange messages.

***

## Overview

The multiplayer system has two parts:

- **Server**: You write a `GameRoom` subclass that holds all game state and validates every action. The server is the single source of truth.
- **Client**: Players connect through `ServerRoom` and send typed messages.

```typescript
// Client: join by matchmaking or room code
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'
const room = await RundotGameAPI.realtime.joinOrCreateRoom<MyProtocol>('tictactoe')
const room = await RundotGameAPI.realtime.joinRoomByCode<MyProtocol>('HX9KWR')

// Server
import { GameRoom } from '@series-inc/rundot-game-sdk/mp-server'
export default class TicTacToe extends GameRoom<MyProtocol> { ... }
```

For long-lived shared worlds, seasons, a shared economy, authoritative state deltas, a turn loop, server-driven player transfers, cross-instance PvP matchmaking, and platform room chat, see the [Advanced Multiplayer API](ADVANCED-MULTIPLAYER.md).

***

## Setup

### Vite plugin

Add `rundotMultiplayerPlugin` to your `vite.config.ts`. This builds your server room code, copies your multiplayer room-type config to `dist/`, and starts a local dev server for testing:

```typescript
import { defineConfig } from 'vite'
import { rundotMultiplayerPlugin } from '@series-inc/rundot-game-sdk/vite'

export default defineConfig({
  plugins: [
    rundotMultiplayerPlugin(),
  ],
})
```

| Option | Type | Default | Description |
|---|---|---|---|
| `configPath` | `string` | auto-detected | Path to your room-type config. When omitted, the plugin uses `rundot/rooms.config.json` |
| `devPort` | `number` | `9001` | Port for the local dev server |
| `threaded` | `boolean` | `false` | Run dev rooms in Worker Threads |
| `maxBundleSize` | `number` | `5242880` | Max server bundle size in bytes (5 MB) |

### Room-type config

This config is a build-time map of room types to their `GameRoom` source files. It is bundled with your game build and uploaded to the version document when you `rundot deploy`; the server reads it to register your room types.

Place your room-type config at `rundot/rooms.config.json`:

```
my-game/
├── rundot/
│   └── rooms.config.json            ← room type → source file map
├── src/
│   └── rooms/
│       └── TicTacToe.ts             ← GameRoom subclass
├── dist/
└── package.json
```

```json
{
  "rooms": [
    {
      "type": "tictactoe",
      "file": "src/rooms/TicTacToe.ts",
      "config": {
        "maxPlayers": 2,
        "allowReconnect": true,
        "reconnectTimeout": 30
      }
    }
  ]
}
```

Each room's `file` path is resolved relative to the **project root**, not to the config file's directory; so paths like `src/rooms/TicTacToe.ts` stay the same when you move the file into `rundot/`.

> Commit `rundot/` to your repo: it's project config like `package.json`, not a build artifact. All three SDK tooling call sites (the Vite build plugin, the local dev server, and esbuild validation) check `rundot/rooms.config.json`.

> **Older file locations.** `rundot/realtime.config.json` and a project-root
> `rooms.config.json` still work but are deprecated: the build warns, and
> `rundot migrate-config` moves either one to `rundot/rooms.config.json`. Keeping
> more than one of these files fails the build and `rundot deploy`. A
> `rundot/rooms.config.json` in the removed Rooms API format (settings keyed by
> game type, such as `{ "necropolis": { ... } }`) also fails: replace it with the
> `{ "rooms": [ ... ] }` shape above.

> **Parties.** Add `"party": { "ready": true }` to one room type to let a RUN
> party enter it together. See [Party API](PARTY.md).

> **One config for deterministic rooms.** A fileless entry in
> `rundot/rooms.config.json` is used by the local Vite authority, copied to
> `dist/rooms.config.json` during build, and derived into hosted-playground
> server config. Do not add a `GameRoom` subclass or a server bundle for a
> deterministic room.

```json
{
  "rooms": [
    {
      "type": "deterministic",
      "deterministic": true,
      "config": { "maxPlayers": 2, "tickRateHz": 60 }
    }
  ]
}
```

> Keep `rundotMultiplayerPlugin()` in **both** serve and build config. On serve it
> starts the local deterministic authority with fake local profiles; on build it
> copies the fileless room config to `dist/rooms.config.json` and emits **no**
> `dist/server-bundle.js` when every room is deterministic. `rundotSyncplayPlugin`
> is a separate plugin with a different job — it statically certifies your
> simulation sources and does not run or emit room config.

#### Large deterministic rooms

A deterministic room above 32 seats uses Syncplay wire protocol 3 (legacy JSON
rooms are capped at 32 seats). Full rules:
[Syncplay: Large rooms](SYNCPLAY.md#large-rooms).

- Create a runtime pin with `createSyncplayRuntimePin({ ..., wireProtocol: 3 })`,
  pass `syncplayRuntime` to `rundotMultiplayerPlugin(...)` in `vite.config.ts`,
  pass matching `wireProtocol: 3` metadata to `createSyncplayRoom` /
  `quickMatchSyncplayRoom`, and set `maxPlayers` in `config`. No `inputSchema`
  of kind `fixed-input` and no `packedInputLayout` are required.
- The RUN room server (Cloud Run) hosts up to 64 seats. A 128-seat room runs
  only on the Durable Object room host.
- Use small integer inputs. A changed input travels in full.
- The input hold needs no game change. A client sends its input only when it
  changes, after a proof of 30 confirmed ticks. The room keeps the last input
  of a seat for up to 7 ticks. A late changed input of a seat in hold applies
  up to the room tolerance (`hardToleranceTicks`) later, in the order the
  client sent it.
- A protocol 3 room refuses a client without the capability `syncplay-v3`. The
  join fails with the error code `PROTOCOL_MISMATCH` and the reason
  `SYNCPLAY_PROTOCOL_MISMATCH`. The player has an old build: build with the
  minimum versions (`@series-inc/rundot-syncplay` `6.0.0-rc.199` and
  `@series-inc/rundot-game-sdk` `5.48.0` for production / `5.49.0` for local
  JSON-schema dev server), deploy, and tell the player to reload.
- Migration: install the minimum versions, opt in with `wireProtocol: 3` on the
  runtime pin and ticket metadata, build, and deploy. A live game keeps the
  protocol of today until a new build.

### Room type fields

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | `string` | *required* | Room type identifier used for matchmaking (e.g. `"tictactoe"`, `"lobby"`) |
| `deterministic` | `boolean` | `false` | When true, the room runs on the built-in deterministic input authority (Syncplay). No `file`/`GameRoom` and no server bundle are required or emitted; only inputs cross the wire. |
| `file` | `string` | *required for server-authoritative rooms* | Path to the file exporting the `GameRoom` subclass, relative to project root. Omit it for `deterministic: true` rooms. |
| `export` | `string` | `"default"` | Named export of the `GameRoom` class |
| `singleton` | `boolean` | `false` | When true, only one room of this type exists. All players join the same room (no matchmaking). |
| `persistent` | `boolean` | `false` | Long-lived shared world keyed by a client-supplied `persistentKey` (up to 256 UTF-8 bytes for new rooms). See [Persistent rooms](ADVANCED-MULTIPLAYER.md#persistent-rooms-shared-worlds). |
| `persistentKeys` | `string[]` | - | Which `persistentKey`s players may request for a persistent room type: literal keys, or templates with `{playerId}` that match only the requesting player's own id. Omit to allow any key. See [Restricting persistent keys](ADVANCED-MULTIPLAYER.md#restricting-persistent-keys). |
| `fillPolicy` | `RoomFillPolicy` | - | Declarative fill, directory, matchmaking queue, gather start, and bot-seat lifecycle policy for deterministic rooms (`directory`: `'private' \| 'public'`, `queue`: `'off' \| 'group' \| 'pair'`, `start`: `'immediate' \| 'full-roster' \| { kind: 'gather', targetHumans, maxWaitSeconds, atDeadline }`, `seats`: `{ vacancies, bots, layout }`). `seats.layout` divides the slots into teams and squads; see [Team and squad seat layout](#team-and-squad-seat-layout). `queue: 'group'` needs a gather `start`. `queue: 'pair'` needs a non-gather `start`. See [Group queue rooms](#group-queue-rooms). |
| `config` | `RoomConfig` | - | Room configuration overrides (see table below) |

For typed config authoring, the file shape is exported from `/mp-server` as `RoomsConfigFile` (`{ rooms: RoomTypeDefinition[] }`), where each entry is a `RoomTypeDefinition` with the fields above and `RoomConfig` is the per-room config below.

### Group queue rooms

A room type with `fillPolicy.queue: 'group'` fills by matchmaking. Players do not create or pick its rooms by hand.

- Call `matchmakeRoom(roomType)` to join the group. The matchmaker creates the room when none is forming.
- `createRoom()` and `joinOrCreateRoom()` throw `GROUP_QUEUE_REQUIRED` on this room type. The error message names the call to use instead.
- The local dev server refuses the same calls with the same code, so a game fails the same way in `vite dev` and in hosted RUN.
- `vite dev` and `vite build` print a warning for each `queue: 'group'` room. The warning names the room type. It is a warning, not a build error.
- For a squad that must join together, use a staged lobby (see [Staged airlock admission](#staged-airlock-admission-stagedairlock)) instead of `createRoom()`.

```typescript
// Hosted RUN and the dev server both refuse this on a queue: 'group' room:
// await RundotGameAPI.realtime.createRoom('squad')           // throws GROUP_QUEUE_REQUIRED

// Use matchmaking instead:
const room = await RundotGameAPI.realtime.matchmakeRoom<MyProtocol>('squad')
```

### RoomConfig fields

| Field | Type | Default | Description |
|---|---|---|---|
| `maxPlayers` | `number` | `10` | Maximum number of players allowed in the room |
| `idleTimeout` | `number` | `300` | Time in seconds before an empty room is disposed (5 min). Allowed: 10–600; a number outside that is clamped, and a negative or non-number value uses the default |
| `autoPersist` | `boolean` | - | **Deprecated, ignored.** There is no automatic save; see [Persistence](#persistence). |
| `persistInterval` | `number` | - | **Deprecated, ignored.** The platform sets the write delay. |
| `allowReconnect` | `boolean` | `true` | Whether to allow reconnections after disconnect |
| `reconnectTimeout` | `number` | `30` | Time in seconds to hold a player slot for reconnection |
| `startLocked` | `boolean` | `false` | Whether the room starts locked (no new joins) |
| `binaryMessages` | `boolean` | `false` | Allow [binary messages](#binary-messages) in this room type. Players on an older SDK can't join it |
| `metadata` | `object` | - | Custom metadata passed to the room on creation |

A few of these are easy to confuse or overlook:

- **`idleTimeout` vs `reconnectTimeout`.** `idleTimeout` is how long an *empty* room lingers before it's disposed (default 300s, allowed 10–600s). A number outside that range is clamped to the nearest bound (`900` → `600`, `3` → `10`); a negative number, `Infinity`, or anything that isn't a number uses the default. Either way the room logs a warning you can read with `rundot rooms logs`, and `this.config.idleTimeout` still holds the value you set. `reconnectTimeout` is how long a *single player's* slot is held after they disconnect (default 30s). Different scopes.
- **`startLocked`.** When `true`, the room begins locked: no joins until you call `this.unlock()`. Useful for staged lobbies where you open joins only after setup.
- **`binaryMessages`.** Turns on [binary messages](#binary-messages) for this room type. A player whose SDK can't read them is refused when joining with `BINARY_MESSAGES_UNSUPPORTED`, so ship the room type only once your game's client is on an SDK that supports them.
- **`metadata` typing.** Its type is `Record<string, unknown>`, so reads like `this.config.metadata?.mode` come back as `unknown` and need a cast or narrowing; they aren't auto-typed.

**Multi-room-type apps:** Add one entry per game mode:

```json
{
  "rooms": [
    { "type": "classic", "file": "src/rooms/Classic.ts" },
    { "type": "party", "file": "src/rooms/Party.ts", "config": { "maxPlayers": 8 } }
  ]
}
```

***

## Testing multiplayer

Rooms need a room server. Which one your game reaches depends on where it runs:

| Where the game runs | Room server |
|---|---|
| `npm run dev` with `rundotGamePlaygroundPlugin()`, when `rundot/` has server config (a file such as `shop.config.json`, simulation config, or deterministic rooms) or a room with server code | Playground's hosted room server |
| Any other `npm run dev` with `rundotMultiplayerPlugin()` | The local room server the plugin starts (port `9001`, or `devPort`) |
| Studio preview | Playground's hosted room server |
| Anywhere else in development | None |
| A deployed release | The live room server |

### On Playground

Playground runs the same room server as live, in the same sandbox, with the same per-room limits. Follow [Testing Locally With Playground](../playground.md) to set it up, and see [Test multiple players](../playground.md#test-multiple-players) to give each tab its own player.

- **Deterministic rooms** work as soon as `npm run dev` starts: it uploads them with the rest of your server config.
- **Deterministic rooms with a Syncplay runtime pin** (`syncplayRuntime` passed to `rundotMultiplayerPlugin`) are uploaded the same way as room code, because the pin exists only in the build output. The upload holds the pinned rooms config and no code, as a deploy does. The notice at the bottom of the page shows it too.
- **Rooms with server code** (a `file`) run on Playground with no deploy. `npm run dev` builds your room code and uploads it when the page loads, and again whenever you save room code or a module it imports. A notice at the bottom of the page shows the upload. Nothing is uploaded when the code hasn't changed.
- An upload takes effect for the next new room. Playground closes rooms still running the previous code a few seconds later, so rejoin to get the new code.
- If your room code doesn't build, nothing is uploaded and rooms keep running the last code that did. The errors are in the dev server's terminal and the browser console.
- When the uploaded room code is in use, it supplies every room type, deterministic ones included. If you remove your last room with server code and your deterministic rooms have no runtime pin, the next page load goes back to the rooms of your server config, or of a build you've deployed to Playground. With a runtime pin, the next page load uploads the pinned rooms config instead.
- Deploying a new build to Playground replaces the uploaded room code: new rooms run the deployed build until the next page load uploads your room code again.
- To run rooms on the local room server instead, start the dev server with `RUNDOT_PLAYGROUND_ROOM_SERVER_URL=local`. Then no room code or pinned rooms config is uploaded. Your server config, deterministic rooms included, still uploads as usual.
- Room servers limit how many rooms one game and one player can hold, on Playground and live. A join over a limit fails at once, with a message saying which limit it hit, and isn't retried:
  - A player can be in at most 8 of a game's rooms at once. A room the player has disconnected from still counts until its reconnect window ends, and a room whose join they abandoned counts too, because the server finishes the join anyway. Leave rooms you're done with.
  - On Playground, a game can have at most 40 rooms at once.
  - A server short of memory starts no new rooms until rooms end. Rooms already running carry on.
- To read your rooms' logs and crashes on Playground, run `rundot rooms logs --env playground` from your game's folder.

### On the local room server

During `vite dev`, `rundotMultiplayerPlugin()` runs your rooms in a local server. It's the fastest loop, but it isn't live:

- Edits to room code reach rooms created after the edit. A room that's already running, including a singleton, keeps the old code until you leave it or restart the dev server.
- Deterministic rooms run only when you pass `rundotMultiplayerPlugin({ deterministicRoomClass: DevSyncplayAuthorityRoom })`, with `DevSyncplayAuthorityRoom` from `@series-inc/rundot-syncplay/node`. Without it, joining one fails.
- With Playground, each tab is the Playground player it signed in as (see [Test multiple players](../playground.md#test-multiple-players)). Without Playground, each tab plays as its own fake player.
- Rooms run in Node, not in the live sandbox. Code that uses a Node-only API works locally and fails live. The build fails on the globals it knows the sandbox lacks, but not on every difference.
- Saves are kept in memory until the dev server restarts. `save()` stores at once, where live writes about 5 seconds later. As live, a singleton or persistent room saves when it ends, and the next join restores it with `onRestore`. A deterministic room starts fresh instead, because the local Syncplay authority can't restore yet.
- Persistent rooms work as live: one room per `persistentKey`, and a key `persistentKeys` doesn't list is refused with `persistent_key_not_allowed`.
- Player messages have the same size and rate limits as live: 30 a second by default, more in deterministic rooms. Past the rate limit a message is refused with `RATE_LIMITED`, a sustained flood closes the socket, and so does a message over about 1.1 MB. Limits on what rooms send, and on room CPU, aren't enforced locally.
- An empty room ends after its `idleTimeout`, as live, and `onDispose` gets `'idle'`. A player who disconnects keeps their seat for the reconnect window first.
- Nothing closes a room on its own, but you can close one to test [room closes](ADVANCED-MULTIPLAYER.md#room-closes). Name the room by its code or id:

  ```bash
  # Close room ABC123 in 30 seconds
  curl -X POST localhost:9001/rooms/ABC123/close -H 'Content-Type: application/json' -d '{"delaySeconds": 30}'
  # Call it off
  curl -X POST localhost:9001/rooms/ABC123/close/cancel
  # Make a persistent or singleton room's save fail at the deadline, so the close is called off with save_failed
  curl -X POST localhost:9001/rooms/ABC123/close -H 'Content-Type: application/json' -d '{"delaySeconds": 5, "failSave": true}'
  ```

  `delaySeconds` runs from 0 to 900. Players and room code get the same countdown, cancel and end events as live.
- Platform services in `this.services` are mocked (with host-enforced `everMemberIds`, keep-best in-memory `leaderboard`, and local `/__mp/invite` support).

Test on Playground before you release.

### When there's no room server

Studio preview in production runs your rooms on Playground's room server, deterministic rooms and rooms with server code alike: each preview load uploads the room code of the build it shows, the same way `npm run dev` does.

When neither Playground's room server nor the local room server is configured, every `RundotGameAPI.realtime` call rejects with `MultiplayerUnavailableError` (`code: 'MULTIPLAYER_UNAVAILABLE'`). Nothing pretends to connect. Check for it with `isMultiplayerUnavailableError`, not `instanceof`:

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'
import { isMultiplayerUnavailableError } from '@series-inc/rundot-game-sdk/mp-client'

try {
  const room = await RundotGameAPI.realtime.joinOrCreateRoom<MyProtocol>('tictactoe')
  startMatch(room)
} catch (error) {
  if (!isMultiplayerUnavailableError(error)) throw error
  showOfflineNotice()
}
```

### Before you deploy

`rundot deploy` fails the `multiplayer-build-missing` preflight check when your project declares room types but the build won't ship them: there's no `rooms.config.json` in the build, or there's no `server-bundle.js` and the built rooms aren't all deterministic. The usual cause is `rundotMultiplayerPlugin()` missing from the build config. Without the check, the release would deploy and every join would fail live. Studio's Publish runs the same check.

***

## Quick Start

### Server: TicTacToe room

```typescript
import { GameRoom, type GameMessage, type GameRoomProps } from '@series-inc/rundot-game-sdk/mp-server'
import type { Player, LeaveReason } from '@series-inc/rundot-game-sdk/mp-server'

// -- Messages --
interface MoveMessage { type: 'move'; position: number }
interface ChatMessage { type: 'chat'; text: string }
interface BoardUpdate { type: 'boardUpdate'; board: string[]; currentTurn: 'X' | 'O' }
type MyProtocol = MoveMessage | ChatMessage | BoardUpdate

export default class TicTacToe extends GameRoom<MyProtocol> {
  private board: string[] = Array(9).fill('')
  private currentTurn: 'X' | 'O' = 'X'

  onCreate() {
    this.log.info('Room created')
  }

  onPlayerJoin(player: Player) {
    this.log.info('Player joined', { id: player.id })
    if (this.playerCount >= 2) this.lock()
  }

  onGameMessage(message: GameMessage<MyProtocol>) {
    const { sender, payload } = message
    switch (payload.type) {
      case 'move':
        this.board[payload.position] = this.currentTurn
        this.currentTurn = this.currentTurn === 'X' ? 'O' : 'X'
        this.broadcast({ type: 'boardUpdate', board: this.board, currentTurn: this.currentTurn })
        break
      case 'chat':
        this.broadcast({ type: 'chat', text: `${sender.username}: ${payload.text}` })
        break
    }
  }

  onPlayerLeave(player: Player, reason: LeaveReason) {
    this.log.info('Player left', { id: player.id, reason })
  }
}
```

### Client: connect and play

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Join or create a room
const room = await RundotGameAPI.realtime.joinOrCreateRoom<MyProtocol>('tictactoe')

// Listen for updates
room.on({
  onMessage(msg) {
    if (msg.type === 'boardUpdate') renderBoard(msg.board)
    if (msg.type === 'chat') showChat(msg.text)
  },
  onPlayerJoined(player) {
    console.log(`${player.username} joined`)
  },
  onPlayerLeft(playerId) {
    console.log(`Player ${playerId} left`)
  },
})

// Send a move
room.send({ type: 'move', position: 4 })

// Leave when done
room.leave()
```

***

## Server: GameRoom

You build the server side by authoring a class that `extends GameRoom`, in your own server file, and registering it in your [room-type config](#room-type-config). You never instantiate it yourself: the platform creates **one instance per active room** and runs it **on the server**, calling your lifecycle hooks (`onCreate`, `onPlayerJoin`, `onGameMessage`, `onPlayerLeave`, `onDispose`) as players join and play.

Inside those hooks, `this` is that room instance, and that is where **all** the room APIs live — `this.broadcast`, `this.sendTo`, `this.players`, `this.clock`, `this.log`, and `this.services`. They are server-side members of your subclass; you never call them from client code or from a bare top-level `import`.

```typescript
// On the server: author and export your room class
import { GameRoom, type GameMessage } from '@series-inc/rundot-game-sdk/mp-server'

export default class MyGame extends GameRoom<Messages> {
  onCreate() {
    // `this` is your room instance — the platform created it and runs it server-side
    this.broadcast({ type: 'ready' })
  }
}
```

### Defining messages

`GameRoom` takes one type parameter:

- **`P`**: A discriminated union of message types (the protocol). Every member must have a `{ type: string }` field. This union covers both client-to-server and server-to-client messages. The exported `Protocol` type (`type Protocol = { type: string }`, importable from `/mp-server`) is the constraint this union must satisfy.

```typescript
// Messages: discriminated union
interface PlaceMessage { type: 'place'; x: number; y: number }
interface ForfeitMessage { type: 'forfeit' }
interface BoardUpdate { type: 'boardUpdate'; board: number[][]; scores: Record<string, number> }
type Messages = PlaceMessage | ForfeitMessage | BoardUpdate

export default class MyGame extends GameRoom<Messages> {
  private board: number[][] = []
  private scores: Record<string, number> = {}
  private phase: 'waiting' | 'playing' | 'ended' = 'waiting'
}
```

The inbound message handed to `onGameMessage` is a `GameMessage<P>`:

```typescript
type GameMessage<P extends Protocol> = {
  sender: Player   // the player who sent it
  payload: P       // the typed message; switch on payload.type to narrow
}
```

Read `message.sender` and `message.payload`, and switch on `message.payload.type` (not `message.type`).

{% hint style="warning" %}
**Don't reuse the field name `type` inside your payload.** On the wire, `broadcast()` / `sendTo()` strip the `type` field and send the rest as `data`; inbound, the payload is reassembled as `{ ...data, type: msgType }`. A field literally named `type` inside your message data is overwritten by the message type, so it can't carry a second meaning. Name it something else (e.g. `kind`, `category`).
{% endhint %}

### Room context

Read-only context available on the room instance inside any hook:

| Property | Type | Description |
|---|---|---|
| `this.roomId` | `string` (readonly) | The room's unique identifier. Useful for logging or keying per-room data. |
| `this.roomType` | `string` (readonly) | The room type name from your room-type config (e.g. `"tictactoe"`). Branch on this in a shared room class that serves multiple game modes. |
| `this.gameId` | `string` (readonly) | The id of the game this room belongs to. |
| `this.versionTag` | `string` (readonly) | The release the room was started under: `"public"` for your live release, `"private"`, `"review"` or a custom tag for a test build. Gate real rewards on `this.versionTag === 'public'`. A [persistent room](ADVANCED-MULTIPLAYER.md#persistent-rooms-shared-worlds) keeps the tag of the release that started it. |
| `this.config` | `Readonly<RoomConfig>` (readonly) | The room's resolved configuration: the [RoomConfig fields](#roomconfig-fields) merged with their defaults. This is the only way to read back values at runtime, including any `metadata` you set in the room-type config. |
| `this.players` | `ReadonlyMap<string, Player>` | All players currently in the room keyed by player id (see [Player object](#player-object)). Includes disconnected players still within the reconnect grace period; check `player.connected`. |
| `this.playerCount` | `number` | Number of players currently holding a slot (shorthand for `this.players.size`). Includes players who are disconnected but still within the reconnect grace period; filter on `player.connected` to count only connected players. |
| `this.locked` | `boolean` (readonly) | Whether the room is currently locked (no new joins). |

```typescript
onCreate() {
  this.log.info('Room created', { roomId: this.roomId, roomType: this.roomType })

  // Read back resolved config (including custom metadata)
  const mode = this.config.metadata?.mode ?? 'classic'
  if (this.roomType === 'party') this.startPartyMode()
}
```

### Lifecycle hooks

All hooks are optional. They can be `async` or synchronous.

| Hook | When it's called |
|---|---|
| `onCreate()` | Room is first created. Initialize game data here. |
| `onPlayerJoin(player)` | A player requests to join. Call `this.reject()` to deny. |
| `onGameMessage(message)` | A player sends a typed message. `message.sender` is the player, `message.payload` is the typed message. Switch on `message.payload.type` to narrow. |
| `onPlayerLeave(player, reason)` | A player leaves. `reason` is `'leave'`, `'disconnect'`, or `'kick'`. |
| `onDispose(reason)` | Room is about to be destroyed. Final cleanup. `reason` says why, e.g. `'idle'` or `'close'`; see [Room closes](ADVANCED-MULTIPLAYER.md#room-closes). |
| `onCloseScheduled(remainingMs)` / `onCloseCancelled()` | Staff scheduled, or called off, a close of this room. See [Room closes](ADVANCED-MULTIPLAYER.md#room-closes). |
| `onRestore(snapshot)` | Room is restored from a persisted snapshot (crash recovery). The snapshot contains everything returned by `getPersistState()`. Use it to manually restore your fields. |
| `onMigrate(snapshot, oldVersion)` | Room is restored but the bundle version changed. Migrate state between versions here. |

{% hint style="info" %}
`onRestore` and `onMigrate` are mutually exclusive. On restore, the harness calls `onMigrate(snapshot, oldVersion)` only when the persisted bundle version differs from the current bundle and you've defined `onMigrate`; otherwise it calls `onRestore(snapshot)`. Both receive the same `state` sub-object (everything `getPersistState()` returned), and clock timings are auto-restored after either hook runs.
{% endhint %}

```typescript
onCreate() {
  this.board = Array(9).fill('')
  this.clock.setInterval('tick', () => this.onTick(), 1000)
}

onPlayerJoin(player: Player) {
  if (this.phase !== 'waiting') {
    this.reject({ reason: 'Game already started' })
  }
}

onGameMessage(message: GameMessage<Messages>) {
  switch (message.payload.type) {
    case 'place':
      this.handlePlace(message.sender, message.payload)
      break
    case 'forfeit':
      this.handleForfeit(message.sender)
      break
  }
}

onPlayerLeave(player: Player, reason: LeaveReason) {
  delete this.scores[player.id]
  this.broadcast({ type: 'boardUpdate', board: this.board, scores: this.scores })
}

onDispose() {
  this.log.info('Room disposed')
}
```

### Messaging

Send typed messages to clients (these arrive via `onMessage` / `onPrivateMessage` on the client):

```typescript
// Broadcast to all players
this.broadcast({ type: 'chat', text: 'Game starting!' })

// Send to a specific player
this.sendTo(playerId, { type: 'hint', text: 'Your turn' })
```

In a room type with `binaryMessages: true`, you can also send and receive raw bytes. See [Binary messages](#binary-messages).

```typescript
// Receive a player's bytes
protected onBinaryMessage(message: BinaryMessage) {
  if (message.msgType === 'input') this.applyInput(message.sender.id, message.bytes)
}

// Send bytes to every player, or to one
this.broadcastBinaryMessage('state', packedState)
this.sendBinaryMessageTo(playerId, 'snapshot', packedSnapshot)
```

### Room control

```typescript
// Lock: prevent new players from joining
this.lock()

// Unlock: allow new joins again
this.unlock()

// Kick a player (triggers onPlayerLeave with reason 'kick')
this.kick(playerId, 'inactivity')

// Reject a join (call inside onPlayerJoin; throws, so nothing after it runs)
this.reject({ reason: 'Room is full' })
```

`reject(options?: RejectOptions)` takes a single optional `{ reason?: string }` (`RejectOptions`, exported from `/mp-server`). `reason` is optional and defaults to `'Join rejected'`. Its return type is `never`: it throws a join-rejected error the harness catches, so any code after `this.reject(...)` is unreachable.

{% hint style="info" %}
`broadcast()`, `sendTo()`, `kick()`, `lock()`, `unlock()`, `reject()`, `save()`, `saveCritical()`, and `getPersistState()` are all `protected`: callable only from inside your `GameRoom` subclass (always via `this.`), never from outside.
{% endhint %}

### Persistence

The default `getPersistState()` returns `{}` (nothing persisted). Override it to control what gets persisted for crash recovery:

```typescript
private board: string[] = []
private currentTurn: 'X' | 'O' = 'X'
private moveHistory: Array<{ player: string; pos: number }> = []

protected getPersistState() {
  return {
    board: this.board,
    currentTurn: this.currentTurn,
    moveHistory: this.moveHistory,
  }
}
```

Call `this.save()` to queue a snapshot of `getPersistState()`. State is written only when you call `save()` and when the room closes; nothing saves on a timer.

What a save does and doesn't guarantee:

- **Delayed.** Saves are batched per room and the write lands about 5 seconds later. A later `save()` in that window replaces the earlier snapshot.
- **No confirmation.** `save()` returns nothing, and room code is never told whether the write succeeded. A write that keeps failing is dropped after 3 retries.
- **Recent changes can be lost.** If the server crashes or is killed, everything since the last completed write is lost, including state players already saw in a broadcast. A graceful shutdown or idle close writes a final snapshot first.
- **State only.** The snapshot is your `getPersistState()` object. Messages and commands aren't logged or replayed.

Don't treat a value as committed just because you called `save()`. Anything that must not be lost or granted twice, such as currency or items, belongs in a platform service like [simulation](#simulation), not only in room state. When you need to know a write landed, use [`saveCritical()`](#confirmed-saves-savecritical).

On crash recovery, `onRestore(snapshot)` is called with the persisted data. Use it to restore your fields:

```typescript
onRestore(snapshot: Record<string, unknown>) {
  this.board = (snapshot.board as string[]) ?? []
  this.currentTurn = (snapshot.currentTurn as 'X' | 'O') ?? 'X'
  this.moveHistory = (snapshot.moveHistory as typeof this.moveHistory) ?? []
}
```

The player list is not part of the snapshot. After a restore, every player still connected to the room joins it again, so `onPlayerJoin` runs for each of them on the restored room.

#### Confirmed saves: `saveCritical()`

`await this.saveCritical()` writes `getPersistState()` right away and resolves with the saved revision number once the write has committed. If nothing was saved, it rejects with a `SaveCriticalError` (exported from `/mp-server`). Its `reason` tells you why:

| `reason` | Meaning |
|---|---|
| `failed` | The write did not land, for example a storage error or state over the size limit. Nothing changed; you can call `saveCritical()` again. |
| `fenced` | Another server instance now runs this room, and this one's writes are refused from now on. |
| `stale` | A newer revision is already stored. |
| `timeout` | Storage did not confirm within 4 seconds. The write may still commit later, so treat the state as possibly saved. A later `saveCritical()` always uses a higher revision. |

```typescript
import { GameRoom, SaveCriticalError, type GameMessage } from '@series-inc/rundot-game-sdk/mp-server'

async onGameMessage(message: GameMessage<Messages>) {
  if (message.payload.type === 'endRound') {
    this.roundResults.push(this.scoreRound())
    try {
      await this.saveCritical()
      this.broadcast({ type: 'roundSaved' })
    } catch (err) {
      const reason = err instanceof SaveCriticalError ? err.reason : 'failed'
      this.log.error('round not saved', { reason })
    }
  }
}
```

Each call uses a higher revision than the room has stored before, including after a restore. On the local dev server `saveCritical()` resolves unless a newer revision is stored, which rejects with `stale`.

### Clock

Named timers with auto-cleanup and crash-recovery support.

On RUN.game servers, a room with no members pauses its repeating timers (`setInterval`, through `this.clock` or the global) until someone joins. One-shot timeouts still fire. A player in their reconnect window still counts, so a brief disconnect doesn't pause the room. Singleton and persistent rooms never pause. Don't count interval ticks to advance game time in a room that can empty; base it on elapsed wall-clock time instead.

```typescript
// Repeating interval
this.clock.setInterval('turnTimer', () => {
  this.timeLeft--
  if (this.timeLeft <= 0) this.endTurn()
  this.broadcast({ type: 'timerUpdate', timeLeft: this.timeLeft })
}, 1000)

// One-shot timeout
this.clock.setTimeout('gameStart', () => {
  this.phase = 'playing'
  this.broadcast({ type: 'phaseChange', phase: 'playing' })
}, 3000)

// Clear a timer
this.clock.clear('turnTimer')

// Check if a timer is active
this.clock.has('turnTimer') // boolean

// Snapshot all active timers (the harness uses this for crash recovery;
// you can call it to inspect or persist timer state yourself)
const snap = this.clock.snapshot() // ClockSnapshot
```

`snapshot()` returns a `ClockSnapshot` capturing every active timer:

```typescript
interface ClockSnapshot {
  timers: Array<{
    name: string         // the timer's name
    intervalMs: number   // interval (setInterval) or delay (setTimeout)
    repeat: boolean      // true for setInterval, false for setTimeout
    startedAt: number    // ms since epoch when the timer was registered
    remainingMs: number  // computed ms left until the next fire
  }>
}
```

`ClockSnapshot` is exported from `/mp-server`. Timers are automatically serialized and restored on crash recovery. In `onRestore`, re-register your timers with the same names; the harness adjusts their remaining time automatically so they resume where they left off rather than restarting from zero:

```typescript
onRestore(snapshot: Record<string, unknown>) {
  this.board = (snapshot.board as string[]) ?? []
  this.timeLeft = (snapshot.timeLeft as number) ?? 30
  // Re-register timers with the same names; harness adjusts remaining time
  this.clock.setInterval('turnTimer', () => this.onTick(), 1000)
  this.clock.setTimeout('gameStart', () => this.startGame(), 3000)
}
```

All timers are cleared automatically when the room is disposed.

### Logger

Structured logging available on `this.log`:

```typescript
this.log.info('Game started', { playerCount: this.playerCount })
this.log.warn('Invalid move attempted', { playerId: sender.id })
this.log.error('Unexpected state', { phase: this.phase })
this.log.debug('Processing message', { type: payload.type })
this.log.critical('Fatal room error', { error: 'something broke' })

// Create a child logger with additional context fields
const playerLog = this.log.child({ playerId: sender.id })
playerLog.info('Player action') // includes playerId in every entry
```

`child(extra: Record<string, unknown>): Logger` returns a **new** `Logger` that merges the parent's context with `extra` into every entry; it doesn't mutate the parent.

The five methods map to Cloud Logging severities: `debug` → `DEBUG`, `info` → `INFO`, `warn` → `WARNING`, `error` → `ERROR`, `critical` → `CRITICAL` (the `LogSeverity` type is exported from `/mp-server`). Locally, the vite dev server writes each line as JSON with `severity`, `message`, an ISO `timestamp`, the logger's context (`roomId` / `roomType`), and your `data` object merged in; `error` and `critical` go to stderr, the other three to stdout.

On RUN.game, `this.log` and `console.*` lines go to your game's room logs, read with `rundot rooms logs` (see the [CLI reference](../cli-reference.md#multiplayer-rooms)). The platform tags each line with its room, and `critical` is shown as `ERROR`. Your `data` and any `child` context print after the message. An `Error` in `data` prints as its name and message, with its stack after the line. A room can log 50 lines per 10 seconds; anything past that is dropped and counted.

### Player object

The `Player` object is passed to lifecycle hooks and available via `this.players` (a `ReadonlyMap<string, Player>`):

| Property | Type | Description |
|---|---|---|
| `id` | `string` (readonly) | Unique player identifier (profileId from RUN.world) |
| `username` | `string` (readonly) | Display name |
| `avatarUrl` | `string \| null` (readonly) | Avatar URL, if available |
| `joinedAt` | `number` (readonly) | Timestamp when the player joined (ms since epoch) |
| `connected` | `boolean` | Whether the player is currently connected (updates on disconnect/reconnect) |

```typescript
// Iterate all players
for (const [id, player] of this.players) {
  if (!player.connected) continue
  this.sendTo(id, { type: 'ping' })
}

// Get player count
this.playerCount // shorthand for this.players.size
```

### Platform services in your GameRoom

`this.services` is a server-side member of **your `GameRoom` subclass instance** — the same `this` as `this.broadcast`, `this.sendTo`, `this.players`, `this.save`, and `this.log` (see [how a GameRoom runs](#server-gameroom)). It exists only inside your room's hooks (`onCreate`, `onGameMessage`, `onPlayerJoin`, etc.), running on the server. It is **not** something you call from a client-side `import` of the SDK; there is no `this` outside the room class.

From inside any hook, `this.services` brokers calls to platform capabilities that can't run in the sandboxed room worker — notifications, leaderboards, UGC reads, game config, simulation, shared economy, the game [database](#database), [player entitlements](#entitlements) and [currency grants](#currency-grants). Every call is async and brokered over the worker bridge, so `await` it. (`ugc.recordUse` is the only stubbed method not available from hosted rooms yet.)

```typescript
// inside your GameRoom subclass — `this` is the room instance, server-side
import { GameRoom, type Player } from '@series-inc/rundot-game-sdk/mp-server'

export default class MyGame extends GameRoom<Messages> {
  async onPlayerJoin(player: Player) {
    const config = await this.services.getGameConfig()
    this.maxRounds = (config.maxRounds as number) ?? 10
  }
}
```

#### Notifications

`this.services.notifications.send(request)` sends an offline push and durable inbox notification via the inbox broker to anyone who has ever joined the room (`everMemberIds`), even if their seat timed out or the `persistent: true` room froze and resumed between turns:

```typescript
async onGameMessage(message: GameMessage<Messages>) {
  if (message.payload.type === 'endTurn') {
    this.advanceTurn()
    const nextPlayerId = this.currentPlayerId
    const next = this.players.get(nextPlayerId)
    if (!next?.connected) {
      await this.services.notifications.send({
        recipientProfileIds: [nextPlayerId],
        template: 'your-turn',
        sourceType: 'room_turn',
        notificationKey: `turn_${this.turnCount}`,
        params: { room: this.roomId },
        fallbackTitle: "It's your turn",
        fallbackBody: `${message.sender.username} just played`,
      }).catch((err) => this.log.warn('notify failed', { code: (err as ServiceError).code }))
    }
  }
}
```

To invite a friend **before** they have ever joined the room (cold challenge), call `RundotGameAPI.realtime.invitePlayers(...)` from the client (see [Inviting players (cold challenges)](#inviting-players-cold-challenges) below). Once they join, they enter host-tracked `everMemberIds` for future server-side notifications.

Set templates in `rundot/inbox.config.json`. Use a top-level `templates` object. Each entry needs a `text` field and can include a `title` field. Each field accepts a string or a map of locale codes to strings. Add an `en` entry to the `text` locale map to provide a fallback for other languages. Room inbox sends use the inbox broker and do not need the RCS messaging setting.

The `NotificationSendRequest` fields:

| Field | Type | Description |
|---|---|---|
| `recipientProfileIds` | `string[]` | Profile ids to notify. Each MUST have joined this room at some point (tracked host-side in `everMemberIds`, up to 1,000 distinct members per room), otherwise the call rejects with `FORBIDDEN_NON_MEMBER`. |
| `template` | `string` | The notification template id to render. |
| `sourceType` | `'realtime_room' \| 'room_turn' \| 'room_end' \| 'room_message'` (optional) | Room notification category persisted to the inbox (`'realtime_room'` default). |
| `notificationKey` | `string` (optional) | Event identifier (e.g. `'turn_4'`) for inbox row & push deduplication. |
| `params` | `Record<string, string \| number>` (optional) | Substitution values for the template. |
| `data` | `Record<string, unknown>` (optional) | Arbitrary payload delivered with the notification. Host-reserved routing keys (`roomId`, `roomType`, `persistentKey`, `roomCode`, `sourceType`, etc.) are stripped from creator `data`; the room server attaches the verified destination automatically. |
| `fallbackTitle` | `string` (optional) | Title used when the template can't render. |
| `fallbackBody` | `string` (optional) | Body used when the template can't render. |

#### Leaderboard

`this.services.leaderboard` lets your `GameRoom` submit server-authoritative scores on behalf of any room participant (`everMemberIds`, including offline/departed match members) and read top entries — bypassing client score tokens and working directly with [`serverOnly`](LEADERBOARD.md#server-authoritative-room-submissions-gameroom) leaderboards:

```typescript
const result = await this.services.leaderboard.submitScore(
  winnerId,
  'pvp_wins',
  winnerScore,
  { matchId: this.roomId },
  { period: 'alltime', duration: matchDurationSec },
)
if (result.accepted) {
  this.log.info('Updated leaderboard rank', { winnerId, rank: result.rank })
}

const top10 = await this.services.leaderboard.getTop('pvp_wins', 10, { period: 'alltime' })
```

| Method | Signature | Description |
|---|---|---|
| `submitScore` | `submitScore(playerId: string, leaderboardId: string, score: number, metadata?: Record<string, unknown>, opts?: { period?: string; duration?: number }): Promise<{ accepted: boolean; rank: number \| null }>` | Submits a server-authoritative score for `playerId` (`everMemberIds` required, else `FORBIDDEN_NON_MEMBER`). Enforces keep-best semantics and leaderboard min/max bounds (`opts.duration` is optional unless explicitly supplied). |
| `getTop` | `getTop(leaderboardId: string, limit: number, opts?: { period?: string }): Promise<Array<{ profileId: string; score: number; rank: number; username?: string; avatarUrl?: string \| null }>>` | Returns up to `limit` (clamped `1..100`) top entries for `leaderboardId` (mode) and optional `period`. |
| `getCohortTop` | `getCohortTop(playerId: string, mode: string, opts?: { period?: string; limit?: number }): Promise<Array<{ profileId: string; score: number; rank: number; username?: string; avatarUrl?: string \| null; zone?: 'promote' \| 'safe' \| 'relegate' \| null }>>` | Requires `playerId` in `everMemberIds`. Returns up to `limit` (clamped `1..100`) ranked entries from `playerId`'s assigned cohort bucket with each entry's `zone` (`[]` if not yet assigned). Throws `INVALID_ARGUMENTS` if the resolved period has no `cohort` config. See [Cohort Leaderboards](LEADERBOARD.md#cohort-leaderboards). |

#### UGC

```typescript
// Fetch a UGC record (null if it doesn't exist)
const item = await this.services.ugc.get(ugcId)
```

`get(ugcId: string): Promise<Record<string, unknown> | null>`.

`this.services.ugc.recordUse` isn't available in hosted rooms yet: on RUN servers and the local dev server it always rejects with `NOT_AVAILABLE`.

#### Game config

`this.services.getGameConfig(): Promise<Record<string, unknown>>` returns the game's server config for the room's `gameId`. Read it once in `onCreate` and cache the values you need.

#### Simulation

The simulation service runs every call on behalf of an acting player; the room maps the `playerId` you pass to that member's profile. Pass the acting member's id first (e.g. `message.sender.id`):

```typescript
// inside your GameRoom subclass — services live on `this`, server-side
async onGameMessage(message: GameMessage<Messages>) {
  if (message.payload.type === 'craft') {
    const result = await this.services.simulation.executeRecipe(message.sender.id, 'craft', {
      recipeInput: message.payload.input,
    })
    this.broadcast({ type: 'crafted', result })
  }
}
```

| Method | Signature |
|---|---|
| `getState` | `getState(playerId: string): Promise<Record<string, unknown>>` |
| `executeRecipe` | `executeRecipe(playerId: string, recipeId: string, input?: Record<string, unknown>, opts?: { idempotencyKey?: string }): Promise<Record<string, unknown>>` |
| `getActiveRuns` | `getActiveRuns(playerId: string): Promise<Array<Record<string, unknown>>>` |
| `getAvailableRecipes` | `getAvailableRecipes(playerId: string): Promise<Array<Record<string, unknown>>>` |
| `grantMeta` | `grantMeta(playerId: string, entityId: string, amount: number, opts?: { idempotencyKey?: string }): Promise<void>` — see [cross-season meta grants](ADVANCED-MULTIPLAYER.md#cross-season-meta-grants) |

Room code can run recipes marked [`serverOnly`](SIMULATION_CONFIG.md#recipe-fields); a player's client cannot. Mark the recipes that pay out rewards `serverOnly` and run them from the room, so a modified client can't call them directly.

##### Retry-safe rewards: `idempotencyKey`

A call that times out (`TIMEOUT`) may still have been applied, so retrying it blindly can pay out twice. Pass your own `idempotencyKey` to `executeRecipe` or `grantMeta` and retry with the same key: the platform applies the first call and answers every repeat with that first call's result, without running it again.

```typescript
const key = `quest:${questId}`
const reward = await this.services.simulation.executeRecipe(playerId, 'quest_reward', { questId }, { idempotencyKey: key })
```

- The key is scoped to **your game + that player**, not to the room. `quest:dragon` can be claimed once per player no matter which room grants it. To make a key per room, put the room id in it (`` `${this.roomId}:quest:dragon` ``).
- Keys are 1-128 characters of `A-Z a-z 0-9 _ - : .`. Anything else is refused with `HTTP_400`.
- A repeat that arrives while the first call is still running is refused with `HTTP_409` (`idempotency-key-in-progress`); retry it a moment later to get the result. If the server stopped mid-recipe, that hold lapses after 15 minutes and a retry runs the recipe again; anything the interrupted call already wrote stays, so keep reward recipes to a single grant where you can.
- A repeat doesn't run the recipe again. A `move_player` in the stored result is carried out only if the platform hasn't recorded that move as done, so a player is never moved twice by the same key.
- If the player has left the room since the first call, a repeat from that same room still resolves with the stored result. A player who isn't in the room can't start anything new: without a stored result the call fails with `FORBIDDEN_NON_MEMBER`.
- Reusing a key for a different recipe or entity is refused with `HTTP_409` (`idempotency-key-conflict`) instead of being silently skipped.
- If the recipe fails (a guard, missing inputs), the key is released, so a later call with the same key can still succeed.
- Without a key, every call applies, as before.

#### Database

`this.services.db` is a key-value database for your game that outlives any one room. Use it for data your rooms keep on the server and players must not be able to write: character data, guilds, world state, market listings. Keys are strings you choose; values are any JSON.

- **One database per game.** Every room of your game can read and write every key of your game. Rooms of other games can't reach it, and neither can players' clients: send players what they need in messages.
- **No ownership.** The platform doesn't check which room or player a key belongs to. What a key means is up to you.
- **Currencies belong in simulation.** Keep currencies and items that must never be duplicated in [simulation](#simulation), whose `idempotencyKey` makes a retried grant apply once. The database has nothing like it: a write that times out may or may not have landed (see [Timeouts](#timeouts)).
- **From the CLI.** `rundot rooms db` shows usage against the quota, lists keys, exports them and deletes them (see [Multiplayer rooms](../cli-reference.md#multiplayer-rooms)).

```typescript
// Types exported from '@series-inc/rundot-game-sdk/mp-server'
interface DbEntry { value: unknown; version: string }

type DbOp =
  | { type: 'set'; key: string; value: unknown; ifVersion?: string | null; ttlMs?: number; playerId?: string }
  | { type: 'remove'; key: string; ifVersion?: string | null }
  | { type: 'check'; key: string; ifVersion: string | null } // writes nothing

type DbWriteResult =
  | { ok: true; versions: Record<string, string | null> }
  | { ok: false; conflicts: Array<{ key: string; version: string | null }> }
```

| Method | Signature |
|---|---|
| `get` | `get(key: string): Promise<DbEntry \| null>` |
| `getMany` | `getMany(keys: string[]): Promise<Record<string, DbEntry>>` — missing keys are left out of the result |
| `list` | `list(prefix: string, opts?: { limit?: number; cursor?: string }): Promise<{ keys: Array<{ key: string; version: string }>; cursor: string \| null }>` |
| `set` | `set(key: string, value: unknown, opts?: { ifVersion?: string \| null; ttlMs?: number; playerId?: string }): Promise<DbWriteResult>` |
| `remove` | `remove(key: string, opts?: { ifVersion?: string \| null }): Promise<DbWriteResult>` |
| `batch` | `batch(ops: DbOp[]): Promise<DbWriteResult>` — all or nothing |

##### Versions and conflicts

Every key has a `version`: an opaque string that changes on every write. Pass `ifVersion` to make a write conditional:

| `ifVersion` | The write lands only if |
|---|---|
| left out | always (the last write wins) |
| a version string | the key is still at that version |
| `null` | the key doesn't exist |

A refused write changes nothing and resolves with `{ ok: false, conflicts }`, giving each conflicting key's current version (`null` if it doesn't exist). A conflict is a result, not an error, so it never throws. A successful write resolves with `{ ok: true, versions }`, the new version of each key it wrote (`null` for a removed key).

`batch` applies 1-100 operations on distinct keys all or nothing: if any condition fails, none of them are written, and `conflicts` lists every failed one. A `check` operation writes nothing; it makes the batch fail unless its key is still at `ifVersion`. Use it when a write is only valid while another key is unchanged:

```typescript
// Record a tournament entry only while the tournament is unchanged (e.g. not closed since we read it)
const tournament = await this.services.db.get('tournament:current')
if (!tournament) return
const result = await this.services.db.batch([
  { type: 'check', key: 'tournament:current', ifVersion: tournament.version },
  { type: 'set', key: `tournament:entry:${player.id}`, value: { score }, playerId: player.id },
])
```

##### Example: character data

Load each player's character when they join, and save changes with `ifVersion`. A conflict means another room saved this character after you read it, for example a room the player just left. Read the latest version, apply the change to it, and save again:

```typescript
import { GameRoom, type GameMessage, type Player } from '@series-inc/rundot-game-sdk/mp-server'

interface Character { level: number; xp: number; items: string[] }

const NEW_CHARACTER: Character = { level: 1, xp: 0, items: [] }

function characterKey(playerId: string) {
  return `player:${playerId}:character`
}

export default class Dungeon extends GameRoom<Messages> {
  private characters = new Map<string, { character: Character; version: string | null }>()

  async onPlayerJoin(player: Player) {
    const entry = await this.services.db.get(characterKey(player.id))
    const character = (entry?.value as Character | undefined) ?? NEW_CHARACTER
    this.characters.set(player.id, { character, version: entry?.version ?? null })
    this.sendTo(player.id, { type: 'character', character })
  }

  onPlayerLeave(player: Player) {
    this.characters.delete(player.id)
  }

  // Applies `change` to the character and saves it, retrying on conflict.
  private async updateCharacter(playerId: string, change: (c: Character) => Character) {
    const key = characterKey(playerId)
    let loaded = this.characters.get(playerId) ?? { character: NEW_CHARACTER, version: null }
    for (let attempt = 0; attempt < 3; attempt++) {
      const character = change(loaded.character)
      const result = await this.services.db.set(key, character, { ifVersion: loaded.version, playerId })
      if (result.ok) {
        this.characters.set(playerId, { character, version: result.versions[key] })
        return character
      }
      const latest = await this.services.db.get(key)
      loaded = { character: (latest?.value as Character | undefined) ?? NEW_CHARACTER, version: latest?.version ?? null }
    }
    throw new Error(`character ${playerId} kept conflicting`)
  }

  async onGameMessage(message: GameMessage<Messages>) {
    if (message.payload.type === 'loot') {
      const item = message.payload.item
      const character = await this.updateCharacter(message.sender.id, (c) => ({ ...c, items: [...c.items, item] }))
      this.sendTo(message.sender.id, { type: 'character', character })
    }
  }
}
```

Pass the change as a function, not the finished value, so a retry applies it to the latest data instead of overwriting another room's save.

##### Keys and player data

- **Name keys by what they hold**, with a separator: `player:{playerId}:character`, `guild:{guildId}`, `market:listing:{listingId}`. `player.id` is the player's profile id, so it's stable across rooms and sessions.
- **Tag every key that holds a player's data with `playerId`** (the profile id, as in the example). When that player deletes their account, the platform deletes every key tagged with them. Keys without a tag are never deleted with an account, so an untagged key holding a player's data outlives their account. The tag grants nothing: it doesn't change who can read or write the key.
- **Each `set` replaces the whole key**, including its tag and expiry. A `set` without `playerId` removes the tag, and a `set` without `ttlMs` makes the key permanent, so pass them on every write.
- **Spread writes across keys.** Writes to one key wait for each other. Many rooms writing a single key, such as a global counter or one "world" key, slow each other down and eventually fail with `DB_BUSY`. Prefer one key per player, guild or listing. For a counter many rooms add to, split it across several keys (`kills:0` to `kills:9`, picking one at random) and add them up when you read it.

##### Listing keys

`list(prefix)` returns the keys that start with `prefix`, in key order, with their versions. Read the values with `getMany`. End a prefix with your separator (`'player:abc:'`, not `'player:abc'`) so it doesn't also match `player:abcd`.

Keys are ordered by their UTF-8 bytes. That is the same as JavaScript's string order for most text, but characters outside the Basic Multilingual Plane, such as emoji, sort after every other character.

A page scans up to `limit` keys (default and maximum 100) and returns the ones that haven't expired. A page can therefore come back empty with a non-null `cursor`. Keep paging until `cursor` is `null`:

```typescript
const keys: string[] = []
let cursor: string | null = null
do {
  const page = await this.services.db.list('guild:', { cursor: cursor ?? undefined })
  keys.push(...page.keys.map((k) => k.key))
  cursor = page.cursor
} while (cursor !== null)
```

##### Expiring keys

`set` with `ttlMs` makes a key expire that many milliseconds later. An expired key reads as absent everywhere: `get`, `getMany`, `list`, and `ifVersion` checks, so a `set` with `ifVersion: null` succeeds on it. Its storage is freed later, typically within 24 hours, and counts toward your quota until then.

##### Timeouts

A call that takes too long rejects with `TIMEOUT`. **The outcome of a timed-out write is unknown:** it may land later, after a read you make now. Retry only a write that's safe to apply twice, such as setting an absolute value. For a change that must apply once, record an operation id inside the value in the same write and check for it before applying again.

In the character example, a timed-out save throws instead of retrying. The room's copy may then be out of date, so the next save conflicts, reads the latest data, and continues from there.

##### Saving at checkpoints

Don't write on every tick or every small change. Keep fast-changing data, such as XP from each hit, in the room, and save it at checkpoints: the end of a fight, a level-up, a trade.

Saves in `onDispose` are best effort. The room is stopped about 5 seconds after shutdown starts, and that includes time spent waiting behind other hooks. Save at checkpoints during play so little is left for the end, and issue the final saves in parallel rather than one after another:

```typescript
async onDispose() {
  // saveCheckpoint is your own method that saves one player's unsaved changes
  await Promise.all([...this.players.keys()].map((id) => this.saveCheckpoint(id)))
}
```

##### Rate limits

Each room has its own limits:

- **Writes:** 20 operations a second, with bursts of up to 100. A batch counts one per operation, so one full batch of 100 fits.
- **Reads:** 50 calls a second, with bursts of up to 100. A `getMany` or `list` counts as one call.

A call over the limit rejects with `DB_RATE_LIMITED` and isn't sent, so nothing is written. Slow down and try again. The limits are per room, so a game with more rooms can make more calls in total.

##### Limits

| Limit | Value |
|---|---|
| Key | 1-256 UTF-8 bytes, no control characters |
| Value | Any JSON, at most 1,000,000 bytes encoded |
| Batch | 1-100 operations on distinct keys. The bytes it replaces, removes and writes together must be at most 8 MiB. |
| `getMany` | At most 100 keys, and at most 8 MiB of values in the response |
| `list` | At most 100 keys scanned per page |
| Storage quota | 5 GiB and 5,000,000 keys per game, counting expired keys until their storage is freed |

A value, batch or response over its limit rejects with `PAYLOAD_TOO_LARGE`, and nothing is written. Bad keys and values, and batches with no operations, more than 100, or the same key twice, reject with `INVALID_ARGUMENTS`.

While your game is over its storage quota, any write that contains a `set` rejects with `DB_QUOTA_EXCEEDED`. Writes of only `remove` and `check` still work, so you can delete data to get back under. Usage is re-measured every 10 minutes, or every minute once it's near the quota, so a game can go slightly over before writes are refused.

In the local dev server, the database is held in memory, shared by every room, and cleared when the server restarts. It has the same versions, conditions, expiry, key order and size limits, but no quota or rate limits.

#### Entitlements

`this.services.entitlements` reads what a player owns: the same [entitlements](ENTITLEMENTS.md) your client sees with `RundotGameAPI.entitlements`, but read by the server, so a player can't fake them. Use it to gate paid content in the room, such as a VIP-only mode or a purchased skin. It's read-only: grant and consume entitlements from the client.

```typescript
async onPlayerJoin(player: Player) {
  const vip = await this.services.entitlements.getQuantity(player.id, 'vip_pass')
  this.isVip.set(player.id, vip > 0)
}

async onGameMessage(message: GameMessage<Messages>) {
  if (message.payload.type === 'justPurchased') {
    // The player bought something on their client; skip the cache.
    const owned = await this.services.entitlements.list(message.sender.id, { fresh: true })
    this.applyUnlocks(message.sender.id, owned)
  }
}
```

- `list(playerId, opts?)` returns the player's live entitlements. `getQuantity(playerId, entitlementId, opts?)` returns the live quantity, or `0`.
- `playerId` must have joined this room at some point (`everMemberIds`); otherwise the call rejects with `FORBIDDEN_NON_MEMBER`.
- `opts.scope` takes the same values as the client API: `'game'` (default), `{ gameId }` for a sibling game you own, or `'owner'` for every game you own.
- Results are cached for up to 30 seconds per player, so a purchase can take that long to show up. Pass `{ fresh: true }` after you know the player bought something. Fresh reads are limited to one per player every 5 seconds; extra ones return the latest result.
- A `NOT_FOUND` or `CROSS_APP_OWNERSHIP_MISMATCH` answer is cached the same way, so retrying it within 30 seconds rejects again without asking the server.
- Each room can make 50 reads that miss the cache in a burst, refilling at 5 a second. Cached reads don't count. Past that, a read rejects with `ENTITLEMENTS_RATE_LIMITED`.
- In the local dev server, every player owns nothing. Call `setEntitlements(playerId, list)` on the mock's `entitlements` service, or replace it with `mockServices.entitlements` in the Vite plugin options.

#### Currency grants

`this.services.currency.grant` gives a player in the room some of a free [game currency](CURRENCY.md). It is the only way to grant a `serverGrantOnly` currency, so use it for currencies that carry value between players: match rewards, leaderboard stakes, anything traded.

```typescript
async onMatchEnd(winnerId: string, matchId: string) {
  const { balance } = await this.services.currency.grant(winnerId, 'trophies', 10, {
    idempotencyKey: `${matchId}:win`,
  })
  this.sendTo(winnerId, { type: 'trophies', balance })
}
```

- `grant(playerId, currencyId, amount, { idempotencyKey })` resolves to `{ currencyId, balance }`, the player's balance after the grant.
- The currency must be declared in `rundot/currencies.config.json` for the tag the room was started under. Premium currencies are refused; free and `serverGrantOnly` currencies are allowed. A grant that would take the balance over `maxBalance` is refused, not clamped.
- `idempotencyKey` is required. A retry with the same key in the same room grants once and returns the current balance. Build the key from your own match or round id, not from a counter that restarts with the room.
- `playerId` must be in the room now; a player who left rejects with `FORBIDDEN_NON_MEMBER`.
- Each room can grant 20 times in a burst, refilling at 2 a second. Past that, a grant rejects with `CURRENCY_RATE_LIMITED`. Grant once at the end of a match or round, not per point scored.
- The ledger records the grant with the room id and the bundle version.
- A grant reaches the room's own `entitlements` reads at once. The player's client is not told: call `RundotGameAPI.currency.getBalance` after the room says it granted.
- A room grant is worth only what the room checked. A room that runs the match, rolls the dice or sees every player's result can award a currency no client can forge. A room that relays a client's "I won" message proves nothing.
- In the local dev server, the mock grants into its `entitlements` service. When the game config passed to the Vite plugin carries `currencies`, it refuses undeclared, premium and over-cap grants the same way.

{% hint style="warning" %}
**Services fail fast.** Every `this.services.*` call rejects with a `ServiceError` on failure — there is no silent success and no fallback. The platform will not paper over a failed call: you decide the game behavior (log, retry, or surface to players). Wrap calls in `try/catch` and branch on `err.code`:

```typescript
try {
  await this.services.simulation.executeRecipe(message.sender.id, 'craft', input)
} catch (err) {
  const code = (err as ServiceError).code
  if (code === 'FORBIDDEN_NON_MEMBER') return // sender isn't a current member
  this.log.error('simulation failed', { code, message: (err as ServiceError).message })
  this.sendTo(message.sender.id, { type: 'error', text: 'Crafting failed, try again' })
}
```

`ServiceError` carries `.code` and `.message`. The codes a caller may see:

| Code | Meaning |
|---|---|
| `TIMEOUT` | The bridge request exceeded its timeout. A timed-out `db` write may still land; see [Timeouts](#timeouts). |
| `NOT_AVAILABLE` | The services bridge is unavailable (e.g. running without it), or the method isn't available on the room server yet (`ugc.recordUse`). |
| `INTERNAL_ERROR` | The brokered HTTP call failed server-side. |
| `HTTP_<status>` | The brokered HTTP call returned that status (e.g. `HTTP_404`, `HTTP_500`, or `HTTP_409` for an `idempotencyKey` still in progress or reused for a different call). |
| `INVALID_ARGUMENTS` | A call's arguments are malformed (e.g. a non-string `idempotencyKey`, invalid notification `sourceType`, or wrong `leaderboard.submitScore` argument types). No HTTP call is issued. For `db`: a bad key, a value that isn't JSON, or a batch of 0 or more than 100 operations or naming a key twice. Nothing is written. |
| `CROSS_APP_OWNERSHIP_MISMATCH` | An `entitlements` read with `scope: { gameId }` named a game owned by a different creator. |
| `NOT_FOUND` | An `entitlements` read with `scope: { gameId }` named a game that doesn't exist. |
| `ENTITLEMENTS_RATE_LIMITED` | This room is over its rate of `entitlements` reads that miss the cache. Slow down. Nothing was sent. |
| `CURRENCY_UNDECLARED` | `currency.grant` named a currency the room's tag doesn't declare. |
| `CURRENCY_PREMIUM` | `currency.grant` named a premium currency. Only a real-money purchase mints one. |
| `CURRENCY_MAX_BALANCE` | `currency.grant` would take the balance over the currency's `maxBalance`. Nothing was granted. |
| `CURRENCY_RATE_LIMITED` | This room is over its rate of `currency.grant` calls. Nothing was sent. |
| `DUPLICATE_REFERENCE` | `currency.grant` reused an `idempotencyKey` this room already used for a different currency. |
| `UNKNOWN_SERVICE` | The requested service/method isn't routable. |
| `FORBIDDEN_NON_MEMBER` | For `notifications.send`, `leaderboard.submitScore` and `entitlements`: a profile ID has never joined this room (`everMemberIds`). For live-seat simulation calls (`executeRecipe`, etc.) and `currency.grant`: the `playerId` is not currently a member of the room. No HTTP call is issued. |
| `DB_QUOTA_EXCEEDED` | The game is over its [database storage quota](#limits). Writes containing a `set` are refused; writes of only `remove` and `check` still work. |
| `DB_BUSY` | Too many rooms wrote the same `db` keys at once. Nothing was written. Retry with backoff, and [spread writes across keys](#keys-and-player-data). |
| `DB_RATE_LIMITED` | This room is over its `db` [read or write rate](#rate-limits). Slow down. Nothing was sent. |
| `PAYLOAD_TOO_LARGE` | A `db` value, a batch's affected bytes, or a response is over its [limit](#limits). Nothing was written. |
{% endhint %}

***

## Client: Connecting and Playing

### Creating and joining rooms

All methods return a `ServerRoom<P>` typed with your message union:

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Create a new room
const room = await RundotGameAPI.realtime.createRoom<MyProtocol>('tictactoe')

// Join by room code (the 6-char code, e.g. "HX9KWR")
const room = await RundotGameAPI.realtime.joinRoomByCode<MyProtocol>('HX9KWR')

// Matchmaking: join an existing room or create one
const room = await RundotGameAPI.realtime.joinOrCreateRoom<MyProtocol>('tictactoe')

// Join a room by roomId, from listPublicRooms or a staged airlock handoff. Only deterministic
// rooms with fillPolicy.directory: 'public', or an airlock destination, admit it; see Public room directory.
const room = await RundotGameAPI.realtime.joinRoomById<MyProtocol>(targetRoomId, {
  airlockTicket, // optional signed InstanceAirlockTicket for staged squad admission
  loadout,       // optional { [entityId]: quantity } for solo custody joins (admission: 'both')
})
```

`createRoom` / `joinOrCreateRoom` accept an optional second argument, and `joinRoomByCode` / `joinRoomById` accept optional `JoinRoomOptions` (`{ signal?: AbortSignal, airlockTicket?: InstanceAirlockTicket, loadout?: Readonly<Record<string, string | number>> }`):

```typescript
const controller = new AbortController()

realtime.joinOrCreateRoom<MyProtocol>('ranked', {
  criteria: { mode: 'ranked', region: 'us' },      // only match rooms whose criteria agree
  createOptions: { maxPlayers: 4, isPrivate: false }, // applied if a new room is created
  airlockTicket,                                    // optional InstanceAirlockTicket
  loadout: { rifle_t2: 1, medkit: 2 },              // optional solo custody loadout (admission: 'both')
  signal: controller.signal,                        // optional AbortSignal to cancel while joining
})

realtime.joinRoomByCode<MyProtocol>('HX9KWR', { signal: controller.signal })
```

When `joinOrCreateRoom` looks for an open room, it skips standard rooms created with `isPrivate: true`, and creates a new room only when no other room qualifies. Singleton and persistent rooms keep their own routing. Invite friends to a private room with its code.

### Public room directory

{% hint style="warning" %}
`listPublicRooms` and `joinRoomById` work only for deterministic (Syncplay) room types whose `fillPolicy` sets `directory: 'public'`. A `GameRoom` room can't set it: the config check rejects a public directory on rooms that aren't deterministic. Apart from a [staged airlock](#staged-airlock-admission-stagedairlock) join, `joinRoomById` refuses every room outside the public directory. A public room outside it, such as a standard `GameRoom` room, is refused with `ROOM_NOT_JOINABLE_BY_ID`, which the SDK doesn't retry. A private room, a persistent or singleton room outside the public directory, or an unknown id is refused with `ROOM_HOSTED_ELSEWHERE`, which the SDK retries (see [Client-side](#client-side)): their ids can be guessed, so the refusal doesn't say whether they exist. For public play in a `GameRoom` game, use [Public matchmaking for GameRoom rooms](#public-matchmaking-for-gameroom-rooms).
{% endhint %}

Room types that declare `fillPolicy: { directory: 'public' }` appear in the live public room directory without writing to Firestore. Call `listPublicRooms(options?)` (`Promise<PublicRoomSummary[]>`) to browse open public rooms, then join a selected entry with `joinRoomById`:

```typescript
const rooms = await RundotGameAPI.realtime.listPublicRooms({
  roomType: 'conquest',
  limit: 20,
})
if (rooms.length > 0) {
  const room = await RundotGameAPI.realtime.joinRoomById<MyProtocol>(rooms[0].roomId)
}
```

When a host environment does not support the public room directory, `listPublicRooms` rejects with error code `PUBLIC_ROOMS_UNSUPPORTED`.

### Public matchmaking for GameRoom rooms

To put strangers together in a `GameRoom` game, call `joinOrCreateRoom`. The server puts the player in an open room of that type whose `criteria` match, or creates one.

For game formats (difficulty, player count, map), use one room type per format, each with its `maxPlayers` in `rooms.config.json` (the default is 10). Room code reads the format from `this.roomType`; it can't read `criteria`, so use `criteria` only for something the room doesn't need to know, such as region:

```json
{
  "rooms": [
    { "type": "beginner-12", "file": "src/rooms/Lobby.ts", "config": { "maxPlayers": 12 } },
    { "type": "master-16", "file": "src/rooms/Lobby.ts", "config": { "maxPlayers": 16 } }
  ]
}
```

```typescript
// Shared by client and room: add your game's own messages to the union
type LobbyProtocol = { type: 'matchStarted' }

// Client: find or open a lobby for the chosen format
const room = await RundotGameAPI.realtime.joinOrCreateRoom<LobbyProtocol>('beginner-12')
// onRaw gets both broadcast() and sendTo(), including a message that arrived while joining
room.onRaw('matchStarted', (): void => startGame())
```

```typescript
// Server (in `class Lobby extends GameRoom<LobbyProtocol>`): start when full,
// and stop new players landing in a match that has started
private started = false

onPlayerJoin(player: Player): void {
  if (this.started) this.reject({ reason: 'Match already started' })
  if (this.playerCount >= (this.config.maxPlayers ?? 10)) this.startMatch(player)
}

private startMatch(joining: Player): void {
  this.started = true
  this.lock() // joinOrCreateRoom skips locked rooms and opens a new one
  // The joining player isn't seated until onPlayerJoin returns, so a broadcast misses them.
  this.broadcast({ type: 'matchStarted' })
  this.sendTo(joining.id, { type: 'matchStarted' })
}
```

- A full or locked room is skipped, so the next player gets a fresh room.
- Don't build your own room directory (in `this.services.db` or anywhere else) and send players to it with `joinRoomById`. That call refuses standard `GameRoom` rooms with `ROOM_NOT_JOINABLE_BY_ID`.
- Don't decide in your own room code which of several rooms a player should get. `joinOrCreateRoom` already does that.
- For invite-only matches, use a separate room type that the game never passes to `joinOrCreateRoom`: create the room with `createRoom`, share its room code, and the friend joins with `joinRoomByCode`. This keeps matchmaking out of it, but doesn't stop a client that asks for that type directly; if that matters, check who may join in `onPlayerJoin`.

### Staged airlock admission (`stagedAirlock`)

For deterministic rooms configured with `fillPolicy.admission: 'staged' | 'both'` (including L3 custody and multi-squad convergence), `RundotGameAPI.realtime` exposes host-bridged staged-admission methods (authenticated automatically by the RUN host / Playground — no raw Firebase tokens needed in game code):

- **`RundotGameAPI.realtime.createStagedLobby(req)`** (`MultiplayerCreateStagedLobbyRequest` → `CreateStagedLobbyResponse`): Phase 1 (leader) — creates a staged lobby via `POST /v1/mp/staged-admission/lobbies` and reserves disjoint slots on the destination room. The host injects `gameId`, `versionTag`, and `shareKey` automatically.
- **`RundotGameAPI.realtime.commitStagedLobby(req)`** (`CommitStagedLobbyRequest` → `CommitStagedLobbyResponse`): Phase 2 (each member) — commits the caller's own seat, optional `role`, `loadout`, and `insured` flag via `POST /v1/mp/staged-admission/commit` and returns a signed `InstanceAirlockTicket`.
- **`RundotGameAPI.realtime.transferStagedLobby(req)`** (`MultiplayerTransferStagedLobbyRequest` → `CommitStagedLobbyResponse`): Atomically transfers live escrowed items from a source room/custody run into a target staged lobby via `POST /v1/mp/staged-admission/transfer` and returns a signed `InstanceAirlockTicket`.
- **`RundotGameAPI.realtime.cancelStagedLobby(req)`** (`CancelStagedLobbyRequest` → `CancelStagedLobbyResponse`): Releases the caller's pre-activation reservation (or cancels an open lobby as leader) via `POST /v1/mp/staged-admission/cancel`.
- **`RundotGameAPI.realtime.joinRoomWithAirlockTicket(ticket, opts?)`**: Validates the signed `InstanceAirlockTicket` and joins its pinned `destinationRoomId`.

The destination room type of a staged lobby must set `fillPolicy.directory: 'public'`. The airlock join finds the room by id, and a room join by id admits only a public-directory room. With the default private directory, every airlock join fails with `ROOM_HOSTED_ELSEWHERE`.

Staged-lobby calls follow the per-game guest opt-in, as `createRoom()` does. In a game that allows guest play, an anonymous player can create, commit, transfer, and cancel a staged lobby, and join with its airlock ticket, without a login prompt. In a game that does not allow guest play, these calls need a signed-in player, and an anonymous player gets a login prompt. `invitePlayers()` and `getUserRooms()` always need a signed-in player. Check `RundotGameAPI.accessGate.requiresSignIn(...)` before a call if your game needs another path for a guest (see [Access Gate](ACCESS_GATE.md)).

When a host or server does not support staged admission, these methods reject with error code `STAGED_ADMISSION_UNSUPPORTED`. Both `@series-inc/rundot-game-sdk` and `@series-inc/rundot-game-sdk/mp-client` also export the lower-level HTTP/transport helpers (`createStagedLobby`, `commitStagedLobby`, `transferStagedLobby`, `cancelStagedLobby`, `STAGED_ADMISSION_CAPABILITY`, `STAGED_ADMISSION_UNSUPPORTED`, `isValidAirlockTicket`, `joinRoomWithAirlockTicket`, `sendStagedHydrationAck`, and `subscribeStagedAdmissionEvents`). Clients advertising `staged-admission` wait for hydration readiness and receive a coordinated activation tick before combat inputs open.

#### Test staged lobbies locally

The local dev server (`npm run dev` with the RUN Vite plugin) serves `createStagedLobby`, `commitStagedLobby`, and `cancelStagedLobby` for a deterministic room type with `fillPolicy.admission: 'staged'` or `'both'`. The dev room reserves the slots with the same slot choice as a hosted room, so `fillPolicy.seats.layout`, `team`, and the refusal codes (for example `STAGED_NO_SQUAD_BLOCK`) behave as they do when hosted. Start a room and keep one player connected in it before you create a lobby: the destination room needs a checksum source. The dev server signs each ticket with a key that changes on each restart, so a ticket from an earlier dev server session is refused. A lobby expires 45 seconds after it is created. The room waits up to 5 seconds for all committed members to arrive. After that time, it admits the members that are present. `transferStagedLobby` is not available locally and rejects with `STAGED_ADMISSION_UNSUPPORTED`. Test transfers in a hosted playground.

### Join a Syncplay squad in the browser

Use RUN SDK 5.42.0 or later with host bridge API v22 or later. Use a Syncplay
build and room host that support verified staged hydration. The lobby leader
shares the lobby ID with the squad. Each signed-in member commits their seat.

When you create the lobby, set `destinationRoomId` to an existing room with a
checksum source. You can also set `joinExisting: true` to find a running room
with players and free seats. Staging fails before it creates a lobby if it
would need to start a fresh room.

```ts
import { joinSyncplayRoomWithAirlockTicket } from '@series-inc/rundot-syncplay/browser'

const realtime = RundotGameAPI.realtime
if (!realtime.commitStagedLobby) throw new Error('This host does not support staged lobbies.')

const { ticket } = await realtime.commitStagedLobby({
  lobbyId,
  idempotencyKey: crypto.randomUUID(),
})

const join = new AbortController()
runner.subscribe(({ status, error, stagedAdmission }) => {
  if (status === 'error') showJoinError(error)
  setControlsEnabled(stagedAdmission?.state === 'active')
  showScheduledTick(stagedAdmission?.activationTick)
  if (stagedAdmission?.state === 'active') showSeat(stagedAdmission.slot)
})

await runner.start({
  mode: 'networked',
  signal: join.signal,
  connect: (signal) => joinSyncplayRoomWithAirlockTicket(realtime, ticket, { signal }),
})
```

Keep calling `runner.update(deltaMs)` during catch-up. The runner sends the
verified receipt and applies the seat claim before it reports the seat as active.
Call `join.abort()` to cancel while the seat is pending. Call `runner.stop()` to
leave the room. The room transport resumes the same seat after a temporary
disconnect, subject to the room's reconnect window.

If you use confirmed presentation frames to enable controls, also check that the
active seat matches the local slot and `frame > activationTick`. The confirmed
presentation frame for simulation tick `T` has frame number `T + 1`.

While a staged lobby is open, keep direct room actions disabled. Check that the
same profile is still signed in after `createStagedLobby` or `commitStagedLobby`
returns. Do not join with a ticket if the profile changed or is now anonymous.
If the player cancels during a lobby request, wait for the reply before you
cancel the lobby or reservation. The abort signal applies to the ticketed join.

Games without peer commands can set `deterministic.commandsPerSecond` to `0`.
Confirmed command batches can still contain the `squad-admitted` authority notice
or its legacy `raid.squad-admitted` form. Accept or ignore these notices in your
command decoder.

Set `fillPolicy.teams.assign` to `"party"` to require one team with enough space
for the squad. Read each `seats[].teamId` from the confirmed admission command. The
`teamKey` groups squad members, and the room reserves the seat numbers.

### Team and squad seat layout

Set `fillPolicy.seats.layout` to put each staged lobby into one squad block of
one team. [Syncplay bots](SYNCPLAY-BOTS.md#team-and-squad-seat-layout) gives
the fields and the slot passes. With a layout, `seats[].teamId` in the
admission command and `teamId` in the join answer come from the slot.

With `teamChoice: 'lobby'`, the lobby leader names the team:

```ts
await RundotGameAPI.realtime.createStagedLobby({ roomType: 'siege', expectedSeats: 3, joinExisting: true, team: 1 })
```

`team` is an integer from `0`. The SDK, the host, and the server each refuse a
value that is not an integer `>= 0`. When the room refuses the lobby, the call
fails with HTTP 409 and one of these codes:

| Code | Cause |
|---|---|
| `STAGED_NO_SQUAD_BLOCK` | No squad block in the teams that the room can use has enough free slots. |
| `STAGED_TEAM_INVALID` | `team` is not a team of the room (`0..teams-1`). |
| `STAGED_TEAM_CHOICE_DISABLED` | The request sets `team`, but the room has no layout or uses `teamChoice: 'balanced'`. |
| `STAGED_SQUAD_TOO_LARGE` | `expectedSeats` is larger than one team. |

With `joinExisting: true`, the server tries the next running room after a
refusal. It returns the refusal code only when no room accepts the lobby.

The receipt names the catch-up base in `snapshotTick` and the exact verified tick
in `appliedThroughTick`. `stateChecksum` is the state checksum at
`appliedThroughTick`. With a stored snapshot, the runner also verifies that
snapshot during restore. With history-only catch-up, the input authority needs
an agreed state checksum from active players at or after the required tick.
A room with only bots and no eligible stored checkpoint has no state checksum
source. Stage into a live room that has an active player or an eligible stored
checkpoint. A fresh staged-only room needs a trusted checkpoint before its
first squad can verify the state.

`criteria` filters matchmaking: a candidate room matches only when every key you pass equals the room's stored value. Omit `criteria` (or pass `{}`) to match any open room. `createOptions.maxPlayers` can only lower a room below its configured cap, never raise it; `criteria`/`createOptions` are ignored for singleton rooms. Passing `signal` aborts an in-flight ticket request, connect, or retry loop with the signal's reason (and leaves the room if abort fires just as the join lands).

On a release other than `public` (`private`, `review`, a custom tag), only the game's owner, its editors, and players who opened the release's share link can create or join rooms. Anyone else is refused with `release_access_denied`, the same rule that decides who can load that build.

### Listing your rooms

`getUserRooms(options?)` lists the rooms the authenticated player belongs to — including live rooms (`'active'`), sleeping `persistent: true` rooms (`'sleeping'`) where the player is an `everMember`, and optionally disposed rooms (`'disposed'`) — returning `RealtimeRoomSummary[]` ordered by most recently updated first.

> **Guest multiplayer note:** `getUserRooms()` is intentionally restricted to signed-in (non-anonymous) accounts and rejects anonymous callers with `AccessDeniedError` / HTTP `403`, even when guest multiplayer is enabled on the game. In games that support guest play, guard this call with `if (!RundotGameAPI.accessGate.isAnonymous())` (or `profile && !profile.isAnonymous`).

```typescript
const rooms = !RundotGameAPI.accessGate.isAnonymous()
  ? await RundotGameAPI.realtime.getUserRooms()
  : []
// Rejoin the most recent room (persistent rooms wake via persistentKey; live rooms join by roomCode)
if (rooms.length > 0) {
  const latest = rooms[0]
  const room = latest.persistentKey
    ? await RundotGameAPI.realtime.joinOrCreateRoom<MyProtocol>(latest.roomType, {
        persistentKey: latest.persistentKey,
      })
    : await RundotGameAPI.realtime.joinRoomByCode<MyProtocol>(latest.roomCode)
}
```

Options (all optional):

| Option | Type | Description |
|---|---|---|
| `appId` | `string` | Filter to a specific app (defaults to the current app) |
| `includeSleeping` | `boolean` | Include sleeping `persistent: true` rooms with `status: 'sleeping'` (default `true`) |
| `includeDisposed` | `boolean` | Also include ended rooms with `status: 'disposed'` (default `false`) |

Each `RealtimeRoomSummary` includes `roomId`, `roomCode`, `roomType`, `appId`, `players`, `maxPlayers`, `isPrivate`, `status` (`'active' | 'sleeping' | 'disposed'`), `createdAt`, and `updatedAt`, plus optional `kind` (`'standard' | 'match' | 'persistent' | 'singleton'`), `persistentKey` (present on persistent rooms), and `roomDestination` (`{ roomType, persistentKey }` for persistent rooms, `{ roomCode }` for live code-joinable rooms, or `null` when no join target applies). Sleeping singleton snapshots are not listed.

### Inviting players (cold challenges) <a id="inviting-players-cold-challenges"></a>

To challenge or invite friends who have **never joined** the room yet, call `RundotGameAPI.realtime.invitePlayers(roomId, recipientProfileIds, opts?)` from an authenticated, non-anonymous player who is already a member of the room (or a past member of a frozen `persistent: true` room):

```typescript
const { results } = await RundotGameAPI.realtime.invitePlayers(
  room.roomId,
  [friendProfileId],
  {
    title: 'Your Challenge Awaits',
    body: 'Tap to play your opening move',
    notificationKey: `invite_${room.roomId}`,
    data: { matchMode: 'ranked' },
  },
)
```

- Sends an inbox row + push notification carrying a host-verified rejoin destination (`persistentKey` + `roomType` for persistent rooms, or `roomCode` for live standard rooms).
- Returns per-recipient outcomes (`status: 'sent' | 'skipped'`, `reason?`), enforcing blocked-user checks, muted-game preferences, max **8** recipients per call, a **15-minute** per-(sender, recipient, game, room) cooldown, and **10** invites per sender/hour/game. Fails with `409 room_unavailable` for expired or unjoinable standard rooms.
- When the recipient taps the notification or inbox item, handle `launchIntent.kind === 'notification'` / `lifecycles.onNotification(params)`: join with `joinOrCreateRoom(params.roomType, { persistentKey: params.persistentKey })` when `params.persistentKey` is present, or `joinRoomByCode(params.roomCode)` otherwise (handling expired-room errors gracefully). Once they join, the server adds them to `everMemberIds` so `this.services.notifications.send` can reach them for future turns.

### Room properties

Read-only properties on the `ServerRoom` interface that reflect room metadata and connection state:

| Property | Type | Description |
|---|---|---|
| `roomCode` | `string` (readonly) | Shareable 6-character room code. Updates when the server moves the player. |
| `roomId` | `string` (readonly) | Identifier of the current room. Updates when the server moves the player. |
| `persistentKey` | `string \| undefined` (readonly) | Key of the current persistent room. Updates when the server moves the player. |
| `playerId` | `string` (readonly) | The current player's ID |
| `players` | `readonly ServerPlayer[]` (readonly) | Authoritative current room roster with `id`, `username`, and optional `avatarUrl` |
| `maxPlayers` | `number` (readonly) | Effective server-enforced player capacity for this room |
| `isCreator` | `boolean` (readonly) | Whether this local player created the room |
| `locked` | `boolean` (readonly) | Whether the room is locked (no new joins) |
| `latency` | `number` (readonly) | Current latency in ms (round-trip / 2) |
| `connectionState` | `ConnectionState` (readonly) | `'connecting'`, `'connected'`, `'reconnecting'`, or `'disconnected'` |
| `pendingClose` | `{ closeAt: number } \| null` (readonly) | The close scheduled for this room, if any. See [Room closes](ADVANCED-MULTIPLAYER.md#room-closes) |

### Events

Register event handlers with `room.on()`:

```typescript
room.on({
  onMessage(message) {
    // Broadcast message from the server
    if (message.type === 'chat') showChat(message.text)
  },
  onPrivateMessage(message) {
    // Message sent only to this player (via sendTo on the server)
  },
  onPlayerJoined(player) {
    // player: ServerPlayer; avatarUrl may be undefined or null, guard before rendering
    showJoinNotification(player.username)
  },
  onPlayerLeft(playerId) {
    removePlayerFromUI(playerId)
  },
  onLock() {
    disableInviteButton()
  },
  onUnlock() {
    enableInviteButton()
  },
  onError(error, detail) {
    // error is a plain string; detail?.code carries the server error code when sent
    showError(error, detail?.code)
  },
  onDisconnect() {
    showDisconnectedOverlay()
  },
  onReconnecting() {
    showReconnectingSpinner()
  },
  onReconnected() {
    hideReconnectingSpinner()
  },
  onCloseScheduled({ closeAt }) {
    showCloseCountdown(closeAt)
  },
  onCloseCancelled() {
    hideCloseCountdown()
  },
  onEnded({ reason, detail, closeCode, attempts }) {
    showRoomEnded(reason, { detail, closeCode, attempts })
  },
})
```

All callbacks are optional: only register the ones you need. The close events are covered in [Room closes](ADVANCED-MULTIPLAYER.md#room-closes), and `onEnded` in [When a room ends](ADVANCED-MULTIPLAYER.md#when-a-room-ends). `onError` receives a plain error `string` (not an `Error` object) and an optional `detail` (`{ code?: string }`). `onEnded` receives `{ reason, detail?, closeCode?, attempts? }` (`RoomEnding`).

The `player` passed to `onPlayerJoined` is a `ServerPlayer`:

| Property | Type | Description |
|---|---|---|
| `id` | `string` | The player's ID |
| `username` | `string` | Display name |
| `avatarUrl` | `string \| null` (optional) | Avatar URL; may be `undefined` or `null`, so guard before rendering an avatar |

### Sending messages

Send typed messages to the server room (arrives in `onGameMessage` on the server):

```typescript
room.send({ type: 'move', position: 4 })
room.send({ type: 'chat', text: 'Good game!' })
```

### Binary messages

Messages from `send` and `broadcast` travel as JSON. When you send a lot of state, such as positions every frame, pack it into bytes yourself and send it as a binary message instead. It goes over the wire as raw bytes, with no JSON or base64, plus a header of a couple of bytes and the message type.

Turn it on for the room type in `rooms.config.json`:

```json
{ "type": "arena", "file": "src/rooms/Arena.ts", "config": { "binaryMessages": true } }
```

Pack and send from the client, and register a handler per message type:

```typescript
// 2 floats: x, y
const bytes = new Uint8Array(8)
const view = new DataView(bytes.buffer)
view.setFloat32(0, x)
view.setFloat32(4, y)
room.sendBinaryMessage('input', bytes)

room.onBinaryMessage('state', (bytes, from) => {
  // from is 'broadcast' or 'direct'
  const view = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength)
  applyState(view)
})
```

On the server, bytes arrive in `onBinaryMessage` and go out with `broadcastBinaryMessage` and `sendBinaryMessageTo` (see [Messaging](#messaging)).

- **Who can join.** A room type with `binaryMessages: true` refuses a player whose SDK can't read binary messages, with the error `BINARY_MESSAGES_UNSUPPORTED`. They need to update the game.
- **`room.supportsBinaryMessages`** is `false` when the room server predates binary messages, and `sendBinaryMessage` then throws.
- **Limits.** Binary messages share the limits of JSON messages: the same message rate per player, the same maximum message size, and the same broadcast rate for room code (a burst of 240, then 120 per second, counted together with `broadcast`).
- **Order.** Binary and JSON messages from the room code reach a player in the order the room code sent them.
- **Early messages.** Messages that arrive before you call `onBinaryMessage` for their type are kept and handed over when you do.

### Leaving

```typescript
room.leave()
```

This closes the connection and triggers `onPlayerLeave` on the server with reason `'leave'`.

### Server time

Get the estimated server time (local time adjusted by server offset):

```typescript
const serverNow = room.getServerTime() // ms since epoch
```

Useful for synchronized countdowns or time-based game logic.

***

## Reconnection

When a player's connection drops, the client puts them back in their seat on a new connection.

### Server-side

- `allowReconnect` (default `true`) enables reconnection. When a player disconnects, their slot is held for `reconnectTimeout` seconds (default 30).
- While disconnected, `player.connected` is `false`. The player is still in `this.players`; they are only removed when the reconnect timeout expires (triggering `onPlayerLeave` with reason `'disconnect'`).

```typescript
onGameMessage(message: GameMessage<Messages>) {
  if (!message.sender.connected) return // ignore messages from disconnected players (shouldn't happen, but defensive)
  // ...
}
```

### Client-side

After a drop the client resumes the player's seat: it reconnects to the same server with a key the server handed it at join, and never mints a new ticket or joins another room. While it can't reach the server it retries with jittered exponential backoff, up to 10 times, each allowing the server 10 s to answer, so about two minutes in all. The server's first answer is final: the seat is back (`onReconnected`), or the session ended (`onEnded`, then `onDisconnect`). A `room:error` with a code is not an answer: the client waits for the close that follows. A server close sets `detail`: 4001 and 4003 give `room-refused`, 4011 gives `ended`, and 1011 or any other code from 4000 up (such as 4000 for an auth timeout or 4008 for a flood) gives `socket-failed`. A close below 4000 other than 1011, or no close in the 10 s, makes the client dial again. Long sessions are cut about once an hour, because the room server request timeout is 3600 s, and resume the same way.

A join refused because the room is hosted by another server instance, or is closing, or whose connection drops before the server confirms it, is retried up to 8 times with a fresh ticket and backoff, about 20 seconds in all. Without a valid [staged airlock](#staged-airlock-admission-stagedairlock) ticket, `joinRoomById` on a private room, a persistent or singleton room outside the public directory, or an unknown id gets the same code, so it is retried too, and still fails. On a standard public room outside the public directory it fails at once with `ROOM_NOT_JOINABLE_BY_ID`.

Join tickets are rate-limited per player, and every attempt, retries included, uses one. A game that makes several join calls in a row, each retried, can run out, and its next join fails with a rate-limit error even when that join would work. Make one join call per player action.

A game's rooms also share a CPU limit on each server. At the limit, that server refuses new rooms of the game with `GAME_CPU_LIMIT`, which the SDK doesn't retry. See the CPU limits in the [CLI reference](../cli-reference.md).

The client fires connection events as the state changes:

| Event | When |
|---|---|
| `onReconnecting` | Connection dropped and the client is resuming the seat, or the room's server is recovering from a crash |
| `onReconnected` | The seat is back, or the room recovered; the room carries on. The event gives the cause: `{ cause: 'socket' }` when the client resumed the seat on a new connection, `{ cause: 'worker' }` when the room's server recovered from a crash on the same connection |
| `onDisconnect` | The session ended; fires right after `onEnded` |
| `onEnded` | This player's session in the room ended (`reason`: `'closed'` or `'lost'`); the client doesn't resume it, and `onDisconnect` follows. Join again to keep playing; see [When a room ends](ADVANCED-MULTIPLAYER.md#when-a-room-ends) |

```typescript
room.on({
  onReconnecting() { showSpinner('Reconnecting...') },
  onReconnected() { hideSpinner() },
  onDisconnect() { showGameOver('Connection lost') },
})
```

To replace the connection on purpose, call `room.reconnect(reason)`. The client closes the current connection, keeps the seat, and resumes it on a new connection with the same retry rules as after a drop. `onReconnecting` fires at once and `onReconnected` with `cause: 'socket'` follows. Messages that the old connection delivered but no handler has read are dropped, and nothing from the old connection reaches a handler after the call. A call while a resume is in progress keeps that resume and does not start a second one. The `reason` is a non-empty string for logs.

`reconnect` throws a `RoomReconnectError` when it cannot start. Its `code` is `'INVALID_REASON'` (empty reason), `'ROOM_LEFT'` (after `leave()`), `'ROOM_ENDED'` (the session ended), or `'RESUME_UNAVAILABLE'` (the room gave no resume key).

```typescript
import { RoomReconnectError } from '@series-inc/rundot-game-sdk'

room.on({
  onReconnected({ cause }) {
    if (cause === 'socket') requestFullState()
  },
})

try {
  room.reconnect('state out of sync')
} catch (error) {
  if (error instanceof RoomReconnectError) showGameOver(error.code)
  else throw error
}
```

Monitor the connection state at any time via `room.connectionState`:

```typescript
if (room.connectionState === 'reconnecting') {
  disableInput()
}
```

***

## Best Practices

- **Use messages for all client updates**: broadcast game state changes via typed messages. Use `this.sendTo(player.id, ...)` inside `onPlayerJoin` to send initial state to new players.
- **Use typed messages**: define a discriminated union for `P` and switch on `payload.type` in `onGameMessage`. This gives you full type safety and autocompletion.
- **Handle disconnects gracefully**: check `player.connected` before time-sensitive logic. Skip disconnected players' turns rather than stalling the game.
- **Persist strategically**: call `this.save()` after every state change you want to survive a crash (game start, round end, a player's progress), and `await this.saveCritical()` after changes you can't afford to lose. Nothing saves automatically between your calls.
- **Use the clock for timing**: prefer `this.clock.setInterval()` / `this.clock.setTimeout()` over raw `setInterval` / `setTimeout` for automatic cleanup and crash-recovery support.

## Common GameRoom patterns

Common multiplayer features are implemented directly in your `GameRoom` — the room is the source of truth, so there's no separate service to call.

### Chat / message history <a id="chat--message-history"></a>

Hold the history in room state, append on each inbound chat, and broadcast it. Replay it to late joiners in `onPlayerJoin`, persist it via `getPersistState()` so it survives crash recovery, and reach offline members via `this.services.notifications.send`:

```typescript
interface ChatEntry { senderId: string; username: string; text: string; at: number }
interface ChatMessage { type: 'chat'; text: string }
interface ChatHistory { type: 'chatHistory'; messages: ChatEntry[] }
type Messages = ChatMessage | ChatHistory

export default class ChatRoom extends GameRoom<Messages> {
  private messages: ChatEntry[] = []

  onPlayerJoin(player: Player) {
    // Replay history to the late joiner only
    this.sendTo(player.id, { type: 'chatHistory', messages: this.messages })
  }

  onGameMessage(message: GameMessage<Messages>) {
    if (message.payload.type === 'chat') {
      const entry: ChatEntry = {
        senderId: message.sender.id,
        username: message.sender.username,
        text: message.payload.text,
        at: Date.now(),
      }
      this.messages.push(entry)
      this.broadcast({ type: 'chatHistory', messages: [entry] })

      // Deliver to members who aren't currently connected
      const offline = [...this.players.values()].filter((p) => !p.connected).map((p) => p.id)
      if (offline.length > 0) {
        this.services.notifications.send({
          recipientProfileIds: offline,
          template: 'new-message',
          fallbackTitle: message.sender.username,
          fallbackBody: message.payload.text,
        }).catch((err) => this.log.warn('notify failed', { code: (err as ServiceError).code }))
      }
    }
  }

  protected getPersistState() {
    return { messages: this.messages }
  }

  onRestore(snapshot: Record<string, unknown>) {
    this.messages = (snapshot.messages as ChatEntry[]) ?? []
  }
}
```

### Proposed moves / turn validation

The room is the authority: validate the move in `onGameMessage`, reject invalid moves by simply not applying them (optionally `sendTo` the sender an error), advance the turn in room state, then `broadcast` the result. It all happens in a single handler — no external round-trip.

```typescript
interface MoveMessage { type: 'move'; cell: number }
interface MoveRejected { type: 'moveRejected'; reason: string }
interface BoardUpdate { type: 'boardUpdate'; board: string[]; currentTurn: string }
type Messages = MoveMessage | MoveRejected | BoardUpdate

export default class TurnGame extends GameRoom<Messages> {
  private board: string[] = Array(9).fill('')
  private currentTurn = '' // player id whose turn it is

  onGameMessage(message: GameMessage<Messages>) {
    if (message.payload.type !== 'move') return
    const { sender, payload } = message

    // Validate: right player, legal cell. Reject by not applying.
    if (sender.id !== this.currentTurn || this.board[payload.cell] !== '') {
      this.sendTo(sender.id, { type: 'moveRejected', reason: 'Invalid move' })
      return
    }

    this.board[payload.cell] = sender.username
    this.currentTurn = this.nextPlayerId(sender.id) // advance turn in room state
    this.broadcast({ type: 'boardUpdate', board: this.board, currentTurn: this.currentTurn })
  }
}
```

### Room data (key/value)

Hold shared key/value data as server-authoritative room state and push it to clients via `broadcast()`. The room state IS the shared data; clients are read-only observers.

```typescript
interface SetMode { type: 'setMode'; mode: string }
interface RoomState { type: 'roomState'; mode: string; round: number }
type Messages = SetMode | RoomState

export default class DataRoom extends GameRoom<Messages> {
  private mode = 'classic'
  private round = 0

  onGameMessage(message: GameMessage<Messages>) {
    if (message.payload.type === 'setMode') {
      // The room decides; clients can't write shared data directly
      this.mode = message.payload.mode
      this.broadcast({ type: 'roomState', mode: this.mode, round: this.round })
    }
  }
}
```

***

## Room as Merge Authority (Collaborative Documents)

When building collaborative canvases, real-time shared editors, or multi-user state synchronization with `@series-inc/rundot-document`, your `GameRoom` acts as the authoritative merge arbiter.

### Architecture

1. **Client State**: Clients mutate local documents optimistically and stream document patch envelopes to the server via `room.send({ type: 'doc:patch', patch })` or `room.sendRaw()`.
2. **Server Arbiter**: The `GameRoom` receives patches, checks permissions, validates invariant integrity, and merges patches deterministically using `@series-inc/rundot-document`'s merge engine.
3. **Broadcast & Convergence**: Merged deltas are broadcast to all connected room members.

### Payload & State Size Limits

Room state is governed by strict payload boundaries:
- **Warning Threshold**: Persisted state (`getPersistState()`) over **6.4 MiB** of JSON triggers console and monitoring warnings.
- **Hard Limit**: Persisted state has a hard ceiling of **8 MiB** of JSON. A save over it is refused and the room reports a `room:error`.
- **Compressed Limit**: State over about 1 MiB is stored compressed, and must compress to under about 1 MiB. Repetitive state (grids, entity lists) usually compresses 5–10x; random or already-compressed data (base64 blobs, encrypted bytes) barely compresses. A save that does not fit is dropped and reported as a `save_failed` realtime error, and `saveCritical()` rejects.
- **Payload Partitioning**: For large documents or shared worlds, do not send the entire document state in every tick or broadcast. Transmit sparse operational transforms or delta patches, and store coarse-grained world slices in persistent storage or cold snapshots.

### Cold State Promotion

Long-running rooms or rooms suspended between active sessions can promote their state to cold storage. Cold state promotion is **explicitly triggered** (via `promote.ts` / server administration workflows) rather than automatically running in an arbitrary background loop. When resuming or hydrating an archived room, retrieve the promoted base snapshot before applying real-time document deltas.
