# Batch presentation

The optional `@series-inc/rundot-syncplay/presentation` entry supports Three.js
and PixiJS without importing either renderer. Existing games can also use `writeBodyMotionInto`
from their public 3D world.

## Read a public 3D world

<!-- syncplay-example: public-motion-frame -->
```ts
import { initPhysics3D, createPhysicsWorld3D, meters } from '@series-inc/rundot-syncplay/physics/3d';
import { createPhysicsPresentation3D } from '@series-inc/rundot-syncplay/presentation';

await initPhysics3D();
const world = createPhysicsWorld3D({ capacity: { bodies: 8, joints: 0 } });
try {
  const body = world.edit(edit => edit.createBody({
    kind: 'dynamic',
    shape: { type: 'sphere', radius: meters(0.5) },
    position: { x: meters(2), y: meters(3), z: meters(4) },
  })).created;
  const presentation = createPhysicsPresentation3D(8);
  const digest = world.digest();
  const frame = presentation.read(world);
  if (frame.count !== 1 || frame.ids[0] !== body.id || frame.poses[0] !== 2) {
    throw new Error('Unexpected presentation pose');
  }
  if (world.digest() !== digest) throw new Error('Presentation changed state');
} finally {
  world.dispose();
}
```

`world` must be the public `PhysicsWorld3D`. Do not pass a core world. The public
writer removes portal proxies, preserves jump flags, normalizes velocity zero,
and exports teleport counters. The reader also accepts an installed runtime's
public checkpoint view. For a world-owned checkpoint, use
`presentation.readCheckpoint(world, checkpoint)`.

Capacity must be an integer from 0 to 100000. An insufficient capacity rejects
the read. Create a larger reader when the game needs more capacity. The arrays
are allocated once by the reader. They require 117 bytes per capacity row,
plus fixed metadata: seven f64 poses, six f64 velocities, one u64 ID, one u8
status, and one u32 teleport counter. The cached u32 ID view shares ID storage.
Native scratch and internal public-writer allocations are additional. Portal
and checkpoint reads are not allocation-free.

The same frame object and arrays are reused. Read only the first `frame.count`
rows. The frame and its arrays are borrowed until the next read. Copy any data
that must survive that read. Do not mutate the arrays, use them as retained
history, or feed presentation state back into authoritative simulation.

`poses` has seven values per body: x, y, z, qx, qy, qz, qw. `velocities` has six:
vx, vy, vz, wx, wy, wz. `ids` holds stable logical IDs. `idWords` exposes each
ID as low and high u32 words on the supported little-endian targets. It permits
ID comparison without creating a BigInt for each lookup. Status and teleport
counter layouts are the same as the public motion writer.

## Three.js

```ts
import { writeThreeInstanceMatrices } from '@series-inc/rundot-syncplay/presentation';

// The game selects compatible bodies for this mesh and owns the slot list.
const slots = [0, 3, 7];
writeThreeInstanceMatrices(instancedMesh, frame, slots);
```

Each slot selects one pose row. The helper writes its matrix into the next
mesh instance and sets `mesh.count`. It checks pose and matrix capacity before
writing. It uses unit scale. Use compatible geometry for each selected body,
or construct custom matrices when instance scale differs.

The game owns the ID-to-slot mapping. Rebuild that mapping after removal or a
restore. Update colors, pick IDs, and other per-instance attributes with the
same mapping. A dense row number is not a stable entity ID. The helper writes
all selected poses, including sleeping bodies.

The older `updateInstancedMeshFromTransforms` helper keeps its existing mask
behavior. Its awake mask does not prove that a renderer has the right pose
after restore or slot changes. Request a full upload for those cases. The new
helper does not use that mask.

### Dirty-only 3D interpolation and GPU range uploads

For large scenes with many sleeping bodies (for example hundreds of debris
pieces where only a handful are awake), use `createPhysicsPoseInterpolator3D`
and `writeDirtyThreeInstanceMatrices` from
`@series-inc/rundot-syncplay/presentation`:

<!-- syncplay-example: dirty-pose-interpolator -->
```ts
import { initPhysics3D, createPhysicsWorld3D, meters } from '@series-inc/rundot-syncplay/physics/3d';
import {
  createPhysicsPresentation3D,
  createPhysicsPoseInterpolator3D,
  PRESENTATION_STATUS_SLEEPING_BIT,
  writeDirtyThreeInstanceMatrices,
} from '@series-inc/rundot-syncplay/presentation';

await initPhysics3D();
const world = createPhysicsWorld3D({ capacity: { bodies: 8, joints: 0 } });
try {
  world.edit(edit => edit.createBody({
    kind: 'dynamic',
    shape: { type: 'sphere', radius: meters(0.5) },
    position: { x: meters(0), y: meters(2), z: meters(0) },
  }));
  const reader = createPhysicsPresentation3D(8);
  const interpolator = createPhysicsPoseInterpolator3D(8);
  const target = {
    count: 0,
    instanceMatrix: {
      array: new Float32Array(8 * 16),
      needsUpdate: false,
      addUpdateRange(_start: number, _count: number) {},
    },
  };

  const frame0 = reader.read(world);
  const isSleeping = (frame0.status[0] & PRESENTATION_STATUS_SLEEPING_BIT) !== 0;
  if (isSleeping) throw new Error('Newly spawned dynamic body should be awake');
  interpolator.push(frame0);
  const written0 = writeDirtyThreeInstanceMatrices(target, interpolator.sample(1));
  if (written0 !== 1 || target.count !== 1) throw new Error('Expected initial upload');

  world.step();
  interpolator.push(reader.read(world));
  const written1 = writeDirtyThreeInstanceMatrices(target, interpolator.sample(0.5));
  if (written1 !== 1) throw new Error('Expected dirty update after step');
} finally {
  world.dispose();
}
```

- `createPhysicsPoseInterpolator3D(capacity)` ingests each fixed-tick
  `PresentationFrame3D` via `push(frame)` and produces an interpolated frame on
  every render frame via `sample(alpha)` (`alpha` in `[0, 1]`).
- Once a row has settled, `push(frame)` skips it in O(1) whenever its pose and
  teleport counter are unchanged (regardless of `status`), without touching
  `poses` or queuing it into `dirtyIndices`. Teleport-flagged rows snap
  immediately on the next sample and then settle cleanly. Callers inspecting
  `frame.status[i]` directly can test the `PRESENTATION_STATUS_SLEEPING_BIT`
  (`0x10`) bitmask.
- `writeDirtyThreeInstanceMatrices(target, frame, slots?, options?)` writes only
  the `frame.dirtyCount` dense indices listed in `frame.dirtyIndices` and calls
  `target.instanceMatrix.addUpdateRange?.(minInstance * 16, span * 16)` when at
  least one matrix changed. Pass `options.slotToInstance` (`Int32Array` or
  `ReadonlyMap<number, number>`) for O(1) subset-mesh mapping when passing
  `slots`.
- It automatically falls back to a full upload (and records a full
  `addUpdateRange?.(0, instanceCount * 16)` range) whenever
  `options.forceFullUpload === true`, `frame.topologyChanged === true`, or
  `target.count !== instanceCount`.

## Rollback-safe audio and VFX cues

When audio or particle effects are projected from deterministic simulation
state, rollbacks, repeated 120 Hz renders of the same tick, rapid impact bursts,
and late-join snapshot hydrations can otherwise replay stale cues. Use
`createRollbackSafeCueDeduplicator` (and `DEFAULT_CUE_LATE_JOIN_JUMP_FRAMES`,
default `120`) from `@series-inc/rundot-syncplay`:

<!-- syncplay-example: rollback-safe-cue-deduplicator -->
```ts
import {
  createRollbackSafeCueDeduplicator,
  DEFAULT_CUE_LATE_JOIN_JUMP_FRAMES,
} from '@series-inc/rundot-syncplay';

const deduper = createRollbackSafeCueDeduplicator({
  lateJoinJumpFrames: DEFAULT_CUE_LATE_JOIN_JUMP_FRAMES,
  defaultCooldownFrames: 4,
  suppressInitialFrame: true,
});

// First observed frame (for example right after snapshot hydration) is primed silently.
const initial = deduper.filter(500, [{ key: 'boom:500', frame: 500, cue: 'boom' }]);
if (initial.length !== 0) throw new Error('Expected initial frame suppression');

// Forward tick fires once; repeated render or rollback to frame 501 is suppressed.
const fired = deduper.filter(501, [{ key: 'hit:501:1', frame: 501, cue: 'hit' }]);
const replay = deduper.filter(501, [{ key: 'hit:501:1', frame: 501, cue: 'hit' }]);
if (fired.length !== 1 || replay.length !== 0) throw new Error('Unexpected cue replay');
```

- `accept(currentFrame, descriptor, options?)` and
  `filter(currentFrame, cues, options?)` track `highFrame` and suppress cues
  already seen or older than `highFrame - maxRetroactiveFrames` (default `0`).
- `cooldownFrames` / `defaultCooldownFrames` throttle by simulation ticks, and
  `cooldownMs` / `defaultCooldownMs` throttle by wall-clock milliseconds (using
  `options.nowMs` when supplied, or `Date.now()` automatically with expired
  entries pruned on every call).
- When `lateJoinJumpFrames > 0` and
  `currentFrame > highFrame + lateJoinJumpFrames`, the deduplicator clears seen
  keys/cooldowns, advances `highFrame`, and suppresses that jumped frame. Pass
  `lateJoinJumpFrames: 0` to disable forward jump detection.
- Call `prime(frame, sessionGeneration, seedKeys)` after snapshot hydration.
  Supply the keys of cues already visible in the snapshot. The deduplicator
  clears old keys and cooldowns, records the supplied keys, and accepts new
  cues on the same frame.
- When you have a session generation, pass it to `accept` or `filter`.
  A change starts a new session.
- When you have no generation token, set `sessionRestartDropFrames` to a
  value greater than the rollback depth. A larger backward frame drop
  starts a new session and applies `suppressInitialFrame`. The default
  value of 0 disables this check.

## PixiJS and 2D

```ts
import { applyPixiTransforms2D } from '@series-inc/rundot-syncplay/presentation';

const frame2d = {
  count: 2,
  ids: ['player', 'crate'],
  poses: new Float64Array([2, 3, 0, 6, 3, 0.5]),
};
applyPixiTransforms2D(frame2d, id => sprites.get(id));
```

For a public 2D physics world, use the reader below. Pass its frame to
`applyPixiTransforms2D` with your game's sprite resolver.

<!-- syncplay-example: public-pose-frame -->
```ts
import { initPhysics2D, createPhysicsWorld2D, meters, radians } from '@series-inc/rundot-syncplay/physics/2d';
import { createPhysicsPresentation2D } from '@series-inc/rundot-syncplay/presentation';

await initPhysics2D();
const world = createPhysicsWorld2D({ capacity: { bodies: 8, joints: 0 } });
try {
  const handle = world.edit(edit => edit.createBody({
    kind: 'static', shape: { type: 'circle', radius: meters(0.5) },
    x: meters(2), y: meters(3), angle: radians(0.5),
  })).created;
  const presentation = createPhysicsPresentation2D(8);
  const digest = world.digest();
  const frame = presentation.read(world);
  const body = world.readBody(handle);
  if (frame.count !== 1 || frame.ids[0] !== body.id
    || frame.poses[0] !== body.x || frame.poses[2] !== body.angle) {
    throw new Error('Unexpected presentation pose');
  }
  if (world.digest() !== digest) throw new Error('Presentation changed state');
} finally {
  world.dispose();
}
```

The 2D reader owns reused motion arrays (`PhysicsMotionFrame2D`): f64 `poses`
(`x, y, angle`), f64 `velocities` (`vx, vy, angularVelocity`), u32 `ids`, u8
`status` (`PRESENTATION_STATUS_SLEEPING_BIT`), and u32 `teleports`. It uses 61
bytes per capacity row, plus fixed metadata and internal native scratch.
Capacity must be an integer from 0 to 100000. The same frame and arrays are
borrowed until the next read. Only the first `count` rows are active.

`presentation.read(source)` accepts either a live `PhysicsWorld2D` or an
installed runtime's `PhysicsCheckpointView2D`. For a world-owned retained
checkpoint handle, use `presentation.readCheckpoint(world, checkpoint)`.

The public `PhysicsWorld2D.writeBodyPosesInto(poses, ids)` and
`PhysicsWorld2D.writeBodyMotionInto(poses, velocities, ids, status, teleports, keys?)`
methods copy live bodies in ascending ID order with one native call. They
include static bodies, leave unused output tails unchanged, and reject short,
detached, overlapping, wrong-type, proxy, subclass, overridden-property, and
native-memory outputs before publishing any row. Plain disjoint views of one
JavaScript buffer are accepted.

A restore can reuse an ID from a discarded future. Rebuild ID-to-object maps
after `restoreCheckpoint`, `restore`, or world replacement. An ID alone does
not identify an object across those operations.

### Dirty-only 2D interpolation and PixiJS updates

For large 2D scenes with many sleeping or static bodies, pair
`createPhysicsPresentation2D` with `createPhysicsPoseInterpolator2D` and
`applyDirtyPixiTransforms2D` from `@series-inc/rundot-syncplay/presentation`:

<!-- syncplay-example: dirty-pose-interpolator-2d -->
```ts
import {
  createPhysicsWorld2D,
  initPhysics2D,
  meters,
  metersPerSecond,
  metersPerSecondSquared,
  radians,
} from '@series-inc/rundot-syncplay/physics/2d';
import {
  applyDirtyPixiTransforms2D,
  createCosmeticDebrisWorld2D,
  createPhysicsPoseInterpolator2D,
  createPhysicsPresentation2D,
} from '@series-inc/rundot-syncplay/presentation';

await initPhysics2D();
const world = createPhysicsWorld2D({
  tickRate: 60,
  initialGravity: { x: metersPerSecondSquared(0), y: metersPerSecondSquared(0) },
  capacity: { bodies: 8, joints: 0 },
});
const debrisSource = createPhysicsWorld2D({
  tickRate: 60,
  capacity: { bodies: 8, joints: 0 },
});
try {
  const mover = world.edit((edit) => edit.createBody({
    shape: { type: 'circle', radius: meters(0.5) },
    x: meters(0),
    y: meters(0),
    vx: metersPerSecond(6),
    angle: radians(0),
  })).created;
  const reader = createPhysicsPresentation2D(8);
  const interpolator = createPhysicsPoseInterpolator2D(8);
  const sprites = new Map<number, { position: { set(x: number, y: number): void }; rotation: number }>([
    [mover.id, { position: { set() {} }, rotation: 0 }],
  ]);

  interpolator.push(reader.read(world));
  const initialCount = applyDirtyPixiTransforms2D(interpolator.sample(1), (id) => sprites.get(id));
  if (initialCount !== 1) throw new Error('Expected initial 2D sprite upload');

  world.step();
  interpolator.push(reader.read(world));
  const sample = interpolator.sample(0.5);
  const updatedCount = applyDirtyPixiTransforms2D(sample, (id) => sprites.get(id));
  if (updatedCount !== 1 || sample.poses[0] <= 0) throw new Error('Expected interpolated 2D sprite update');

  const debris = createCosmeticDebrisWorld2D(debrisSource, { maxBodies: 4, defaultTtlFrames: 2 });
  debris.spawnBodies([{ shape: { type: 'circle', radius: meters(0.2) } }]);
  const stepResult = debris.step();
  if (stepResult.activeCount !== 1) throw new Error('Expected active 2D cosmetic debris');
  debris.clear();
} finally {
  world.dispose();
  debrisSource.dispose();
}
```

- `createPhysicsPoseInterpolator2D(capacity)` ingests each fixed-tick
  `PhysicsMotionFrame2D` via `push(frame)` and produces an
  `InterpolatedPresentationFrame2D` via `sample(alpha)` (`alpha` in `[0, 1]`).
  Settled rows with unchanged pose and teleport counters are skipped in O(1),
  angles interpolate along the shortest arc across `±π`, and teleport-flagged
  rows snap immediately.
- `applyDirtyPixiTransforms2D(frame, resolve, options?)` visits only
  `frame.dirtyIndices[0..dirtyCount)` when topology is unchanged, falling back
  to a full pass whenever `frame.topologyChanged` or `options.forceFullUpdate`
  is `true`.

You can also populate the generic 2D frame contract from another projection.
Its IDs can be an array or a typed array. Use a stable ID resolver and return
`undefined` for an object that should not receive an update.

The helper sets position and rotation. The game owns sprite creation, removal,
textures, hierarchy, camera conversion, and scale. Remove render objects whose
IDs leave the projection. Reuse a resolver and buffers in the render loop.
Neither renderer helper creates temporary vectors or matrices. BigInt array
reads and application callbacks can still allocate.

A 2D simulation can drive a Three.js view, and a game can project 3D poses into
a PixiJS scene. The game defines that coordinate conversion. The helpers do
not force one renderer or simulation dimension.

## Performance and determinism

The legacy `writeBodyTransformsInto` uses a constant number of native calls for
plain, separate output buffers. Proxies, subclasses, overridden view
properties, shared output storage, and views into native memory keep the old
interleaved path. Transform tails remain unchanged. Non-empty reads clear the
entire status mask. Empty reads do not allocate or clear it.

A failed native batch rejects the whole fast-path read. That path does not emit
the old per-body failure bit. Successful output and state match the frozen
reference tests. Authority arithmetic, checkpoint formats, and supported platforms are
unchanged. The 3D artifacts are unchanged. The 2D artifact adds only read-only
pose and record-size exports; it does not change simulation arithmetic.

Synthetic browser and emulator results select candidates. They do not predict
phone frame rate. Measure the complete game inside the RUN host before claiming
a device gain. A game must adopt the bulk path before its players benefit.

## Destructible structures, skinned bone matrices, and cosmetic debris

- **Deterministic destructible structures** (`@series-inc/rundot-syncplay`):
  Use `createDestructibleStructureState`, `damageDestructibleStructure`,
  `isDestructibleFragmentIntact`, `resolveDestructibleNavmeshDisabledRegions`,
  and `encodeDestructibleStructureMask` / `decodeDestructibleStructureMask` to
  track 1-bit-per-fragment intact masks, structural-support cascade collapses,
  breach navmesh region updates, and deterministic detached-fragment impulses.
- **Zero-allocation skinned mesh updates (`writeSkinnedMeshBoneMatrices`):**
  Updates a `THREE.SkinnedMesh` skeleton directly from a structure's `Uint32Array`
  intact mask and live detached rigid-body transforms (`PresentationFrame3D`).
  Parent-first bone order and scratch matrices are cached per skeleton in a
  `WeakMap`, updating `skeleton.bones` transforms and `skeleton.boneMatrices`
  without per-frame heap allocations.
- **Client-side cosmetic debris (`createCosmeticDebrisWorld3D` and `createCosmeticDebrisWorld2D`):**
  Non-authoritative render-only rigid-body debris worlds for detached chunks and
  particles that stay strictly isolated from authoritative rollback state (both
  reject worlds attached to an installed authoritative runtime).
  Use `spawnBodies(inputs, ttlFrames?)` with deterministic FIFO `maxBodies` and
  TTL eviction.
