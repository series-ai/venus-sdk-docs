# Syncplay: Lag compensation

Fair hitscan for fast 3D shooters. When a player fires, they're aiming at where
targets appeared **on their screen** — which, thanks to prediction and network
delay, is a few ticks behind the confirmed simulation. Lag compensation **rewinds
the world to the frame the shooter actually saw**, validates the shot there, and
applies the result — without letting a client forge favorable timing.

Import lag-compensation helpers from `@series-inc/rundot-syncplay` or
`@series-inc/rundot-syncplay/browser`. Import the physics world from
`@series-inc/rundot-syncplay/physics/3d`. This page builds on the
[Syncplay guide](SYNCPLAY.md) and [Physics](SYNCPLAY-PHYSICS.md).

{% hint style="info" %}
**When you need this.** Use lag compensation only for hitscan weapons in
latency-sensitive 3D games. A projectile weapon does not use this page. It uses
physics queries instead — see [Projectile weapons](#projectile-weapons) below.
{% endhint %}

***

## Projectile weapons

A weapon that simulates a travelling bullet does not rewind anything. It also
does not need a separate hit-finder. Build it out of the physics queries:

1. Keep the projectile in your simulation state, next to the players.
2. Advance it inside the runtime `step`, one fixed tick at a time.
3. Each tick, sweep it from its previous position to its new position. Use
   `physics.shapeCast()` for a bullet with a radius. Use `physics.raycast()`
   for a zero-radius bullet. A sweep finds targets between the two positions.

Both query methods are part of the canonical 3D physics world.

```typescript
// inside the runtime step, once per tick, for each live projectile.
// physics is a PhysicsWorld3D. Speed is the distance for this fixed tick.
const hit = physics.shapeCast({
  shape: { type: 'sphere', radius: 0.1 },
  x: bullet.x, y: bullet.y, z: bullet.z,
  dx: bullet.dx, dy: bullet.dy, dz: bullet.dz,
  maxDistance: bullet.speed,     // the distance this tick covers
  filter: { maskBits: 3n },      // query filter: hit categories 1 and 2
})[0]

if (hit !== undefined) {
  applyDamage(hit.bodyId, hit.distance)
} else {
  bullet = advance(bullet)       // ordinary state, rolled back with the rest
}
```

The projectile is then predicted, rolled back and checksummed like all other
simulation state, and it stops where the simulation says it stops. A rewind does
not give you that. See [Physics & collision](SYNCPLAY-PHYSICS.md) for the world,
the collision filters and the query options.

A game with both weapon classes uses both mechanisms. They do not conflict. Lag
compensation reads the target history buffer. The projectile sweep reads the
physics world.

***

## The pattern

```
createDeterministicLagCompensation3DHistory({ physicsWorld, maxStoredFrames, occluders })
history.recordTargets(targets)          // each tick: snapshot hitbox positions
history.validateShot(shot)              // on fire: rewind + test + return a verdict
```

The history is a **ring buffer of past hitbox states**. You record every tick;
when a shot arrives you validate it against the rewound world. The result tells you
whether it hit, missed, was occluded, or was rejected for bad timing.

***

## Recording target history

```typescript
import { createDeterministicLagCompensation3DHistory } from '@series-inc/rundot-syncplay/browser'

const history = createDeterministicLagCompensation3DHistory({
  physicsWorld: physics,
  maxStoredFrames: 128,       // includes the current frame
  maxRewindFrames: 16,        // optional limit for explicit shots
  occluders: worldBodies,     // see the id and layer requirements below
})

// every tick, record each target's hitbox:
history.recordTargets(state.players.map((p) => ({
  frame: ctx.frame,
  targetId: p.id,
  x: p.x, y: p.y, z: p.z,     // world units, plain numbers
  radius: p.hitRadius,
  pose: p.crouching ? 'crouching' : 'standing',
})))
```

`DeterministicLagCompensatedTarget3D`: `{ frame, targetId, x, y, z, radius, pose,
headOffsetX?, headOffsetZ? }` (`pose: 'standing' | 'crouching' | 'prone'`).

### A character that leans

Set `headOffsetX` and `headOffsetZ` to move the head hitbox away from the target
position. The values are metres in **world space**, so rotate the lean by the yaw
of the character first. The chest does not move.

```typescript
history.recordTargets([{
  frame: ctx.frame, targetId: 'slot-1', x, y, z, radius: 0.28, pose: 'standing',
  headOffsetX: lean * rightX,   // rightX, rightZ: the unit right vector of the character
  headOffsetZ: lean * rightZ,
}])
```

The history stores the offset for each frame. It is part of `checksum()` and
`snapshot()`, and `rewind` interpolates it like the position. A target with no
offset, or with 0 on both axes, keeps the same record and checksum as before.

### Shots without a physics world

`physicsWorld` is optional. Omit it when your shots need no occluders:

```typescript
const history = createDeterministicLagCompensation3DHistory({ maxStoredFrames: 11, maxRewindFrames: 10 })
history.recordTargets(targets)
const result = history.validateShot(shot)
```

`validateShot` and `validateShotBatch` then test the hitboxes in TypeScript. The
game does not have to call `initPhysics3D` or load `physics.wasm`. The results are
equal bit for bit to the results with a world, and a snapshot from one kind of
history restores in the other. Test your own walls before you apply the hit.

These need a `physicsWorld` and throw without one: `occluders`, a snapshot with
occluders, and `validateBallisticShot`. The standalone validators always need it.

The history object:

| Member | Purpose |
|---|---|
| `recordTargets(targets)` | Store this tick's hitbox states. |
| `rewind(frame, shooterSlot?)` | Reconstruct the hitboxes the buffer can supply at `frame`. It can omit a target — read the rule below. |
| `validateShot(shot)` | Rewind + test a shot; returns a verdict. |
| `validateShotBatch(shots)` | Validate shots and return results in input order. |
| `snapshot()` / `restore(snapshot)` | Save and load target history with the game state. |
| `checksum()` | Deterministic hash of the buffer. |

**`rewind` does not reconstruct every known target.** It applies two rules:

* If the buffer holds a record at exactly `frame`, `rewind` returns those exact
  records only. A target without a record at that frame is dropped, even when
  the buffer holds records on both sides of it.
* If no record sits at `frame`, `rewind` interpolates. It returns a target only
  when the buffer holds a record **before** `frame` and a record **after** it.

A target with no bracketing pair is left out silently. The shot then cannot hit
it, and the result is a guaranteed `miss` on every peer. The newest edge of the
buffer is where this happens most: with `latencyFrames: 0` the rewind frame is
the current frame, and no record exists after the current frame yet.

**So record the current tick's targets before you validate any shot on that
tick.** Call `recordTargets` first, `validateShot` second, in the same step.

***

## Validating a shot

```typescript
const result = history.validateShot({
  id: 'shot-42',
  shooterSlot: 0,
  shotFrame: ctx.frame,       // the frame of the state that the input applies to
  latencyFrames,              // derive it — see "Derive latencyFrames" below
  x, y, z, dx, dy, dz,        // origin + direction, plain numbers
  maxDistance,
  weapon: 'rifle',            // 'rifle' | 'shotgun' | 'burst' — a label only
  // REQUIRED and never empty. One ray per pellet, including a single-ray rifle:
  // an empty array returns reason: 'invalid-shot' for every call.
  pellets: [{ dx, dy, dz }],
  maxHistoryFrames: 128,
})

if (result.reason === 'hit') applyDamage(result.hitTargetId, result.distance)
```

**`weapon` is telemetry, not behaviour.** The field is required and its enum is
closed, but the validator never reads it. `pellets` alone decides what happens:
a `'rifle'` with five pellets casts five rays, and a `'shotgun'` with one pellet
casts one. Use `weapon` for logs, UI labels and analytics. Do not model your
weapon taxonomy on these three names.

Every pellet must point close to the shot direction. The validator normalizes
both, and the dot product must be at least `0.95`. One pellet outside that cone
returns `invalid-shot` for the whole shot.

`DeterministicLagCompensatedShot3DResult`:

| Field | Meaning |
|---|---|
| `reason` | `'hit'` \| `'miss'` \| `'occluded'` \| `'stale-frame'` \| `'future-frame'` \| `'invalid-shot'` |
| `rewindFrame` | The supplied frame, or `shotFrame - latencyFrames` when the shot omits it. The result preserves integer requests outside the allowed range. For a malformed explicit frame, the result uses 0. |
| `hitTargetId` / `hitboxId` | What was hit. |
| `distance` | Hit distance. |
| `pelletHits` | Pellets that connected (shotguns). |
| `checksum` | Deterministic hash of the resolution. |

The rejection codes let **your own sim logic** drop malformed or backdated
shots:

| Code | When the validator returns it |
|---|---|
| `stale-frame` | The frame is below the allowed range. With an explicit frame, this includes a frame older than the oldest stored target frame. |
| `future-frame` | The rewind frame is greater than `shotFrame`. For an explicit authoritative shot, the comparison uses `acceptedShotFrame`. |
| `invalid-shot` | The explicit rewind frame is not a safe integer, a required limit is missing or invalid, or the shot fields are invalid. |

### Rewind to the displayed frame

In `local-only` mode, copy `context.remoteViewFrame` into the shot input.
When the confirmed input applies, pass this value as `rewindFrame`. Set
`shotFrame` to the frame of the state that the input applies to. Read it
before the simulation step. `latencyFrames` must still be an integer.

Set `maxHistoryFrames` and `maxRewindFrames` in game code. A 3D history can
take `maxRewindFrames` at construction. This value applies to every explicit
shot against the history. At construction, the history rejects a capacity
below `maxRewindFrames + 1`. The extra frame holds the current state.
The standalone 3D and 2D validators take both limits on the shot. Supply
the same limits on all peers.

The earliest allowed frame is the greatest of 0, the oldest stored target
frame, and `shotFrame - min(maxRewindFrames, maxHistoryFrames)`. The upper
bound is `shotFrame`. The authoritative variant uses `acceptedShotFrame` as
the frame for both bounds and uses `maxLatencyFrames` as the rewind limit.

Keep target history in deterministic game state. If you use a history
object, save `history.snapshot()` in that state and restore it during
hydration and rollback. A late joiner can receive a shot that refers to a
frame before its snapshot. If the snapshot omits the history, the joiner
can reject a shot that the other peers register as a hit.

***

## Server-authoritative validation

`validateDeterministicAuthoritativeLagCompensatedShot3D(physicsWorld, history,
occluders, shot, context)` adds a `DeterministicAuthoritativeLagCompensation3DShotContext`. A
validator that DOES know when a shot was received (a game running its own
authoritative server, or a future platform-side validator) supplies that context.
The function then rejects every shot that disagrees with it.

The context carries **four** integers. All four are required:

| Field | Meaning |
|---|---|
| `acceptedShotFrame` | The frame the authority accepts as the moment of the shot. Must be `>= 0`. |
| `serverReceiveFrame` | The frame the authority received the shot on. Must be `>= acceptedShotFrame`. |
| `maxHistoryFrames` | The history depth the authority allows. Must be `> 0`. |
| `maxLatencyFrames` | The limit for measured receive latency and explicit rewind. Must be `>= 0`. |

`maxLatencyFrames` is the field that closes the "claim huge latency to rewind
arbitrarily far" hole. `serverReceiveFrame` bounds nothing on its own.

The function derives the latency as `serverReceiveFrame - acceptedShotFrame`. It
does **not** correct a client's claim. It rejects a shot that disagrees with the
context, so the shot must satisfy all three equalities:

* `shot.shotFrame === context.serverReceiveFrame`
* `shot.latencyFrames === context.serverReceiveFrame - context.acceptedShotFrame`
* `shot.maxHistoryFrames === context.maxHistoryFrames`

A broken equality, a measured latency above `maxLatencyFrames`, or a
malformed context returns `invalid-shot`. When the shot supplies an explicit
`rewindFrame`, the rewind limit counts from `acceptedShotFrame`. If the receive
frame is 10, the accepted frame is 6, and `maxHistoryFrames` is 4, frame 2 is
allowed when `maxLatencyFrames` is at least 4 and the stored history reaches
frame 2.

On the standard deterministic room there is no such server-side adjudicator
today; the bound is only as trustworthy as the context your sim feeds it.

The lower-level functions are available if you want to build a custom flow:

| Function | Purpose |
|---|---|
| `rewindDeterministicLagCompensatedTargets3D(history, frame)` | Get interpolated hitbox states at a past frame. |
| `buildDeterministicLagCompensatedHitboxProxies3D(history, frame, shooterSlot?)` | Build [physics bodies](SYNCPLAY-PHYSICS.md) for the rewound hitboxes (raycast against them yourself). |
| `validateDeterministicLagCompensatedShot3D(physicsWorld, history, occluders, shot)` | Stateless validation (no history object). |

***

## Occluder and target id requirements

These three conventions are load-bearing and produce results that are wrong on
every peer identically, so no convergence test can catch them.

**Occluder ids must start with `occluder.`** That prefix is the only thing
separating "the shot hit a wall" from "the shot hit a player". Occluders and
hitbox proxies are raycast together as one body list, and the result is
classified by the prefix alone. A wall named `wall-3` comes back as
`reason: 'hit'` with `hitTargetId: 'wall-3'`, and you apply damage to it.

```
wall id "wall-3"          -> hit       hitTargetId: "wall-3"
wall id "occluder.wall-3" -> occluded  hitTargetId: ""
```

Occluders must also carry a `layer` that intersects mask `3`; generated hitbox
proxies use `layer: 1`.

**`targetId` must be exactly `slot-<slot>` and contain no `.`** Self-exclusion is
a string match against `slot-${shooterSlot}`, so any other naming makes
`shooterSlot` a silent no-op and a player can hit their own hitbox at point-blank
range. `hitTargetId` is recovered by slicing the hitbox id at its first `.`, so a
dot inside `targetId` returns a truncated id.

**The default hitbox shape is metre-scaled.** Each target becomes two bodies: a
chest capsule at `y + 0.45` with `halfHeight 0.55` and your `radius`, and a head
sphere of radius `0.28` at `y + 1.35` standing or `y + 0.85` crouching. The
constants assume a humanoid about 1.8 units tall. For a different character, set
`behaviorRevision: 2` and `poseHitboxes` when you create the history. Each pose
takes `{ chestRadius?, chestOffsetY, chestHalfHeight, headOffsetY, headRadius }`.
Use the same values on every peer.

## Determinism notes

- Record targets **every tick** at a consistent point in your step, so the buffer
  is identical on every client.
- Positions, radii and distances are plain IEEE-754 doubles, **not** fixed-point.
  `rewind` interpolates them with an ordinary lerp. Only the shot and pellet
  directions are quantized: the validator normalizes each one onto a grid of
  1/10000 before it casts. Determinism here rests on every peer reproducing the
  same double arithmetic. Frame numbers and `latencyFrames` are integers.
- Lag compensation decides *hit/miss*. On its own it does not stop a lag-switch
  cheat. Use the authoritative variant and bound the rewind with
  `maxLatencyFrames`.

### Put the history in your rollback state

The history buffer is **part of simulation state**. The object that
`createDeterministicLagCompensation3DHistory` returns is a closure over mutable
arrays, so you cannot capture it by reference. A captured reference is not a
copy: it reads the buffer as it is now, and the checksum diverges after the first
rollback. `snapshot()` and `restore()` are the seam. Wire them into the same
`captureState` / `restoreState` pair the runtime already uses:

```typescript
const history = createDeterministicLagCompensation3DHistory({
  physicsWorld,
  maxStoredFrames: 128,
  occluders: worldBodies,
})

const runtime = createInstalledRuntimeAdapter<GameState, Input>({
  identity,
  sessionConfigBytes,
  captureState: () => ({ ...state, shotHistory: history.snapshot() }),
  restoreState: (saved) => {
    state = saved
    history.restore(saved.shotHistory)   // NOT: history = saved.shotHistory
  },
  frameOf: (saved) => saved.tick,
  step: (inputs) => {
    // recordTargets(...) first, validateShot(...) second
  },
})
```

`restore()` throws `Deterministic lag compensation history snapshot checksum
mismatch` when the snapshot's `maxStoredFrames` differs from the live object's,
or when the snapshot content does not match its own checksum. So construct the
history with the same `maxStoredFrames` on every peer and in every replay.

### Derive latencyFrames, do not hard-code it

`latencyFrames` states how far behind the confirmed simulation the shooter's
view was. A magic constant such as `3` is wrong on most connections. The runner
publishes both counters you need, and the package root exports
`millisecondsToFrames`:

```typescript
import { millisecondsToFrames } from '@series-inc/rundot-syncplay'

// on the firing client, at the moment the player fires:
const viewLag = Math.max(0, runner.predictedThrough - runner.appliedThrough)
const latencyFrames = Math.min(viewLag, MAX_HISTORY_FRAMES)

// RTT-derived alternative. netStats.rttMs is -1 until the first time-sync pong,
// and millisecondsToFrames throws on a negative input, so guard it:
const rttMs = runner.netStats?.rttMs ?? -1
const fromRtt = rttMs < 0 ? 0 : millisecondsToFrames(rttMs / 2, tickRate)
```

`millisecondsToFrames` is exported from the package root, not from `/browser`.

Send the resulting `latencyFrames` with the shot as ordinary input. Every peer
must validate the same number. A peer that reads its own local counters at
validation time produces a different verdict and desyncs the room.

Keep enough target frames to cover the shot history limit. A derived frame
outside the shot history limit returns `stale-frame`. If the frame is within
that limit but the stored history has no samples for it, the derived path
can return `miss`. With an explicit frame, the validator also rejects
requests older than the oldest stored target frame.

***

## Ballistic projectile mode & prone pose

For projectiles with finite muzzle speed and gravity drop that traverse multiple
simulation frames, use `validateDeterministicLagCompensatedBallisticShot3D` or
`validateDeterministicAuthoritativeLagCompensatedBallisticShot3D`:

- **Pose support:** `DeterministicLagCompensatedTarget3D.pose` accepts `'standing'`,
  `'crouching'`, and `'prone'`, scaling target hitbox height/radius deterministically.
- **Multi-tick stepping:** Pass `speedMetersPerSecond`, `gravityMetersPerSecondSquared`,
  `tickRateHz`, `maxFlightFrames`, and optional `projectileRadiusMeters`. Each tick
  evaluates against the rewound target snapshot for that flight frame and static
  occluders.
- **`pending-history` continuation:** When a bullet's flight reaches past the
  latest recorded target frame in `history`, the validator returns
  `outcome: 'pending-history'` along with an opaque `pendingState` (including a
  cryptographic/canonical `shotDigest` bound to the shot parameters). On a later
  tick after new target frames are recorded, re-call the validator passing
  `continueFrom: previousResult.pendingState` to resume deterministically from
  the exact intermediate trajectory without restarting the shot. Passing a
  mismatched `shotDigest` or tampered state fails closed.

***

## See also

- [Physics & collision](SYNCPLAY-PHYSICS.md) — shots resolve against 3D bodies and occluders.
- [Movement (KCC)](SYNCPLAY-MOVEMENT.md) — `stepDeterministicFpsAim` produces the aim direction shots use.
- [Syncplay guide](SYNCPLAY.md) · [session runner](SYNCPLAY.md#session-runner) — the `appliedThrough` and `predictedThrough` counters used above.
