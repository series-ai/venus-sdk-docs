# Syncplay: 2D physics

Import the 2D physics API from
`@series-inc/rundot-syncplay/physics/2d`. Its TypeScript interface uses the
Syncplay C++ core compiled to WASM.

## Public values

| Value | Purpose |
| --- | --- |
| `initPhysics2D()` | Load and initialize the C++ and WASM service. Await it before world creation. |
| `createPhysicsWorld2D(definition)` | Create one owned 2D world after initialization. |
| `createPhysicsRuntimeAdapter2D(config)` | Wrap a `PhysicsWorld2D` in a simple rollback-capable Syncplay runtime adapter. |
| `createPhysicsInstalledRuntimeAdapter2D(options)` | Full installed Syncplay runtime adapter for `PhysicsWorld2D` with `GameCodec2D` (bytes or sections + RLE), async chunked donor staging, strong SHA-256 commitments, `PhysicsQueryView2D` auto-wiring, and optional speculative `predictionCulling`. |
| `createPhysicsQueryView2D(world)` | Create a frozen read-only query view over a `PhysicsWorld2D` (auto-supplied to `createLocalPrediction2D` in `local-only` mode). |
| `createPhysicsDebugOverlay2D(world, options?)` | Build deterministic body-local wireframe segments for all 7 native shapes (`arc` renders as `contour`), contacts, and joints with truncation budgets. |
| `createGameByteSection(...)`, `createGameByteSectionFrom(...)`, `createMemoizedGameByteSectionEncoder(...)`, `readGameByteSectionInto(...)` | Structured section byte helpers for `GameSectionsCodec2D`. |
| `encodeRleBytes(...)`, `decodeRleBytes(...)`, `DEFAULT_MAX_RLE_DECODED_BYTES` | Deterministic run-length encoding helpers for sparse game state sections. |
| `collidePhysics2D(a, b)` | Calculate the exact native manifold for two bodies. |
| `computeTimeOfImpact2D(a, b, options)` | Calculate the native time of impact for two moving bodies. |
| `calculatePhysics2DSubmergedGeometry(...)` | Calculate exact submerged area and centroid. |
| `calculatePhysics2DSubmergedGeometryBatch(...)` | Calculate submerged geometry for many bodies. |
| `decodeContactFeatureId2D(...)`, `mirrorContactFeatureId2D(...)` | Read or reverse a stable contact feature pair. |
| `particleFluidAbi` | Read the particle-fluid ABI and capacity constants. |
| `normalizeParticleFluidConfig(...)`, `normalizeParticleFluidState(...)` | Validate and copy particle-fluid values. |
| `initFluidParticleGrid2D(...)`, `emitFluidParticle2D(...)` | Create or add to deterministic particle-fluid state. |
| `stepFluidParticles2D(...)` | Advance deterministic particle-fluid state. |
| `sampleFluidMedium2D(...)`, `queryFluidMedium2D(...)` | Sample density and flow at a point. |
| `compound2D` | Build compound authoring data, bounds, and mass properties. It does not create an owned compound body. |
| `stepDeterministicVehicleState2D(...)` | Advance top-down 2D deterministic vehicle dynamics before `world.step()`. See [SYNCPLAY-VEHICLES-2D.md](./SYNCPLAY-VEHICLES-2D.md). |
| `createDeterministicVehicleState2D(...)` | Initialize deterministic vehicle state bound to a chassis body ID. |
| `DEFAULT_CAR_2D`, `DEFAULT_BIKE_2D` | Pre-configured vehicle definitions. |

## Public types

| Type | Purpose |
| --- | --- |
| `PhysicsBodyId2D` | Stable logical body ID. Use it to resolve a new handle after restore. |
| `PhysicsJointId2D` | Stable logical joint ID. Use it to resolve a new handle after restore. |
| `PhysicsBodyHandle2D` | Opaque body handle for one world epoch. |
| `PhysicsJointHandle2D` | Opaque joint handle for one world epoch. |
| `PhysicsWorldDefinition2D` | Fixed-step settings and capacity for a world. |
| `PhysicsWorldCapacity2D` | Body and joint capacity limits. |
| `PhysicsBody2D` | Body state returned by `readBody()`, including optional `key`. |
| `PhysicsBodyInput2D` | Body input for create and replace operations, including optional unique UTF-8 `key` (1–64 bytes). |
| `PhysicsBodyMotion2D` | Scalar motion snapshot returned by `readMotion()` (`x`, `y`, `angle`, `vx`, `vy`, `angularVelocity`, `sleeping`, `teleports`). |
| `PhysicsBodyAabb2D` | World-space axis-aligned bounding box returned by `readBodyAabb()`. |
| `PhysicsBodyTransform2D` | Direct transform update payload for `setBodyTransform()`. |
| `PhysicsBodyTypeUpdate2D` | Batched body-type entry for `setBodyTypes()`. |
| `PhysicsExplosionOptions2D` | Radial impulse options for `explode()`. |
| `PhysicsCheckpoint2D` | Opaque retained checkpoint handle. |
| `PhysicsCheckpointInfo2D` | Frame and live counts returned by `checkpointInfo()`. |
| `PhysicsCheckpointView2D` | Read-only view of a retained checkpoint passed to installed-runtime `GameCodec2D` and `createPhysicsPresentation2D`. |
| `PhysicsQueryView2D` | Frozen read-only query/read subset of `PhysicsWorld2D`. |
| `PhysicsRuntimeAdapter2DConfig`, `PhysicsRuntimeCheckpoint2D` | Configuration and checkpoint handle types for `createPhysicsRuntimeAdapter2D()`. |
| `PhysicsInstalledRuntimeAdapter2DOptions`, `PhysicsInstalledGameContext2D`, `PhysicsInstalledPreviousState2D`, `PhysicsPredictionCulling2DOptions` | Options and callback context types for `createPhysicsInstalledRuntimeAdapter2D()`. |
| `GameCodec2D`, `GameBytesCodec2D`, `GameSectionsCodec2D`, `GameByteSection`, `MemoizedGameByteSectionEncoder`, `DecodeRleBytesOptions` | Game-state codec and byte-section types for installed 2D runtimes. |
| `PhysicsDebugOverlay2D`, `PhysicsDebugOverlayOptions2D`, `PhysicsDebugShapeKind2D`, `PhysicsDebugWireframeShape2D`, `PhysicsDebugContactRecord2D`, `PhysicsDebugJointRecord2D` | Deterministic 2D wireframe, contact, and joint debug overlay types. |
| `PhysicsJoint2D` | Joint state returned by `readJoint()`. |
| `PhysicsJointInput2D` | Stable joint input for create and replace operations. |
| `PhysicsShape2D` | Stable circle, box, capsule, polygon, segment, chain, contour, or arc shape. |
| `PhysicsArcQuadrant2D` | Quadrant identifier for quarter-circle circular arc edges (`'ne'`, `'nw'`, `'sw'`, or `'se'`). |
| `PhysicsContourEdge2D` | Line or quadrant-arc contour edge definition. |
| `PhysicsContourLoop2D` | Open or closed contour loop composed of line and arc edges. |
| `PhysicsEditOps2D` | Operations available inside `edit()`. |
| `PhysicsEditResult2D` | Created handles and removal results from `edit()`. |
| `PhysicsLatestOutputs2D` | Latest contact, joint, reaction, and break outputs. |
| `PhysicsContactEvent2D` | Sorted enter, stay, or exit pair event. |
| `PhysicsCollisionManifold2D` | Exact pair normal, depth, points, separation, and feature IDs. |
| `PhysicsContactFeature2D`, `PhysicsContactFeaturePair2D`, `PhysicsContactPoint2D` | Stable manifold feature and point records. |
| `PhysicsFeatureApi2D` | Type of the `compound2D` feature namespace. |
| `PhysicsTimeOfImpactResult2D` | Hit state, time, normal, point, separation, and iteration count. |
| `PhysicsTimeOfImpactOptions2D` | Direct moving-pair CCD options. |
| `PhysicsFluid2D`, `PhysicsFluidInput2D`, `PhysicsFluidId2D`, `PhysicsFluidHandle2D` | Bounded owned fluid region values and identities. |
| `PhysicsFluidParticle2D`, `PhysicsParticleFluidConfig2D`, `PhysicsParticleFluidState2D` | Deterministic particle-fluid values. |
| `PhysicsSubmergedBody2D`, `PhysicsSubmergedFluid2D`, `PhysicsSubmergedGeometry2D` | Exact submerged-geometry inputs and result. |
| `PhysicsRaycastQuery2D` | Raycast input. |
| `PhysicsOverlapQuery2D` | Overlap input. |
| `PhysicsOverlapContact2D`, `PhysicsOverlapContactPoint2D` | Overlap contact records and manifold points. |
| `PhysicsShapeCastQuery2D` | Shape-cast input. |
| `PhysicsClosestPointsQuery2D` | Closest-point input. |
| `PhysicsCastHit2D` | Raycast or shape-cast hit. |
| `PhysicsClosestPointResult2D` | Closest-point result. |
| `PhysicsWorldInfo2D` | Backend, frame, settings, count, and capacity data. |
| `PhysicsWorld2D` | Complete owned-world interface. |
| `PhysicsError2D` | Stable Syncplay physics error type. |

## World lifecycle

<!-- syncplay-example: physics2d-world-lifecycle -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({
  tickRate: 30,
  initialGravity: { x: syncplayUnits.metersPerSecondSquared(0), y: syncplayUnits.metersPerSecondSquared(-9.8) },
  capacity: { bodies: 16, joints: 4 },
})
const body = world.edit((edit) => edit.createBody({
  shape: { type: 'circle', radius: syncplayUnits.meters(0.5) },
  y: syncplayUnits.meters(4),
})).created
world.step()
world.readBody(body)
world.dispose()
```

The world owns its fixed time step. Do not pass a time value to `step()`. Use
metres, kilograms, seconds, and radians.

## Stable shapes

API v1 supports circle, box, capsule, strict convex counter-clockwise polygon,
segment, chain, contour, and arc shapes. A segment can include adjacent ghost points. A chain
can be open or closed. The native solver keeps one-sided edge behavior.

<!-- syncplay-example: physics2d-stable-shapes -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({ capacity: { bodies: 8, joints: 0, contourEdges: 16 } })
const bodies = world.edit((edit) => ({
  circle: edit.createBody({ shape: { type: 'circle', radius: syncplayUnits.meters(0.25) } }),
  box: edit.createBody({ shape: { type: 'box', halfX: syncplayUnits.meters(0.25), halfY: syncplayUnits.meters(0.5) }, x: syncplayUnits.meters(1) }),
  capsule: edit.createBody({
    shape: { type: 'capsule', halfLength: syncplayUnits.meters(0.5), radius: syncplayUnits.meters(0.2) }, x: syncplayUnits.meters(2),
  }),
  polygon: edit.createBody({
    shape: { type: 'polygon', vertices: [
      { x: syncplayUnits.meters(-0.5), y: syncplayUnits.meters(-0.5) },
      { x: syncplayUnits.meters(0.5), y: syncplayUnits.meters(-0.5) },
      { x: syncplayUnits.meters(0), y: syncplayUnits.meters(0.5) },
    ] },
    x: syncplayUnits.meters(3),
  }),
  segment: edit.createBody({
    kind: 'static',
    shape: { type: 'segment', point1: { x: syncplayUnits.meters(-1), y: syncplayUnits.meters(0) }, point2: { x: syncplayUnits.meters(1), y: syncplayUnits.meters(0) } },
    x: syncplayUnits.meters(4),
  }),
  chain: edit.createBody({
    kind: 'static',
    shape: { type: 'chain', vertices: [
      { x: syncplayUnits.meters(-1), y: syncplayUnits.meters(0) }, { x: syncplayUnits.meters(0), y: syncplayUnits.meters(1) }, { x: syncplayUnits.meters(1), y: syncplayUnits.meters(0) },
    ] },
    x: syncplayUnits.meters(5),
  }),
  contour: edit.createBody({
    kind: 'static',
    shape: {
      type: 'contour',
      loops: [{
        start: { x: syncplayUnits.meters(0), y: syncplayUnits.meters(0) },
        edges: [
          { kind: 'line', to: { x: syncplayUnits.meters(5), y: syncplayUnits.meters(0) } },
          { kind: 'arc', center: { x: syncplayUnits.meters(5), y: syncplayUnits.meters(5) }, radius: syncplayUnits.meters(5), quadrant: 'se', convex: true },
        ],
      }],
      fill: 'boundary',
    },
    x: syncplayUnits.meters(6),
  }),
  arc: edit.createBody({
    kind: 'static',
    shape: {
      type: 'arc',
      center: { x: syncplayUnits.meters(0), y: syncplayUnits.meters(0) },
      radius: syncplayUnits.meters(2),
      quadrant: 'ne',
      convex: true,
    },
    x: syncplayUnits.meters(12),
  }),
})).created
world.readBody(bodies.contour)
world.dispose()
```


### Contour terrain and quadrant arcs

Studio terrain authored in Forge or generated by runtime platformer tools uses
structured piecewise contours and circular arcs rather than disjoint segments:

- `contour`: An authored shape composed of one or more open or closed loops of
  connected edges. Each edge is either a straight line (`{ kind: line, to: { x, y } }`)
  or a circular arc (`{ kind: arc, center: { x, y }, radius, quadrant, convex }`).
  Quadrants are specified as `ne`, `nw`, `sw`, or `se`.
- `arc`: A standalone quarter-circle arc shape convenience shorthand defined by
  `{ type: arc, center, radius, quadrant, convex }`, normalized into a single-arc contour.
- Fill mode:
  - `boundary`: Thin chain-like terrain boundary.
  - `solid`: Solid ground with an interior; dynamic bodies penetrating the interior are recovered outward toward the surface.

### The free-side rule

Contour boundaries follow the strict free-side convention:
- For boundary loops, collision contact normals and surface raycast hits engage only
  when approaching or penetrating from the free (outward) side of the edge.
- Approaching from behind the boundary produces zero collision impulse and is ignored
  by queries, preventing snagging on internal geometry and enabling seamless multi-loop
  slopes, caves, and overhangs.

### Deterministic query tie-order contract

All 2D queries (`raycast`, `shapeCast`, `closestPoints`, `overlap`, and `overlapContacts`)
strictly obey the deterministic tie-order contract:
- Hits at distinct distances are ordered strictly by distance value ascending (`first.distance < second.distance`).
  Distances differing by even a single ULP (unit in the last place) are ordered numerically without epsilon collapse.
- When distances tie bit-for-bit, or for unranked queries (`overlap`, `overlapContacts`),
  results are ordered deterministically by `bodyId` ascending, followed by `featureId` ascending.
- Result ordering is completely independent of body creation order, pointer layout, and allocator state.

## Queries

### Collision filters, sensors, triggers, and CCD

2D bodies support `layer`, `mask`, `trigger`, and `sensor` fields.

`layer` and `mask` are unsigned 32-bit integers. Both default to 1.
Solid response requires each body's mask to include the other body's layer.
`trigger` and `sensor` are Boolean values. Both default to false.
Either flag prevents solid impulse and position correction for the pair.
Readback and checkpoints retain these fields. `latest().contacts` reports
sorted enter, stay, and exit events with the pair material and trigger or
sensor state.

Bodies also support a Boolean `ccd` setting. It defaults
to false. Creation, replacement, readback, and checkpoints retain it.
Invalid values fail before an edit changes state. The native world uses the
shared continuous-collision clock for enabled dynamic bodies. Use
`computeTimeOfImpact2D` when game code needs the direct pair result.

Query filters add `layerMask`, `hitSolids`, `includeSensors`, and
`includeTriggers`. `layerMask` is an unsigned 32-bit integer. It defaults to
`0xffffffff`. The native query requires a nonzero intersection with the body's
layer. It does not use the body's response mask. `hitSolids` defaults to true.
`includeSensors` and `includeTriggers` default to false. All three require
Boolean values. A body with both flags requires both inclusion flags.
Filtering occurs before the result limit. These fields combine with
`bodyKinds` and `excludeBodyIds`. Query ABI is 2. The filter record is 16 bytes.
Query hit IDs and `excludeBodyIds` use persistent numeric body IDs.

<!-- syncplay-example: physics2d-restoration-filters -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({
  initialGravity: { x: syncplayUnits.metersPerSecondSquared(0), y: syncplayUnits.metersPerSecondSquared(0) },
  capacity: { bodies: 2, joints: 0 },
})
const filtered = world.edit((edit) => {
  edit.createBody({ kind: 'static', shape: { type: 'circle', radius: syncplayUnits.meters(1) } })
  return edit.createBody({
    shape: { type: 'circle', radius: syncplayUnits.meters(1) }, x: syncplayUnits.meters(1), mask: 0, sensor: true,
  })
}).created
world.step()
const state = world.readBody(filtered)
if (state.x !== 1 || state.mask !== 0 || !state.sensor) {
  throw new Error('2D filter state or non-response failed')
}
const query = { x: syncplayUnits.meters(1), y: syncplayUnits.meters(0), shape: { type: 'circle' as const, radius: syncplayUnits.meters(0.5) } }
if (world.overlap(query).includes(filtered.id)) {
  throw new Error('A default query included a sensor')
}
const sensorHits = world.overlap({ ...query,
  filter: { hitSolids: false, includeSensors: true }, maxResults: 1 })
if (sensorHits.length !== 1 || sensorHits[0] !== filtered.id) {
  throw new Error('Sensor filtering did not occur before the result limit')
}
world.dispose()
```

<!-- syncplay-example: physics2d-queries -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({ capacity: { bodies: 2, joints: 0 } })
world.edit((edit) => edit.createBody({
  kind: 'static',
  shape: { type: 'box', halfX: syncplayUnits.meters(1), halfY: syncplayUnits.meters(1) },
}))
world.raycast({ x: syncplayUnits.meters(-3), y: syncplayUnits.meters(0), dx: 1, dy: 0, maxDistance: syncplayUnits.meters(10) })
world.overlap({ x: syncplayUnits.meters(0), y: syncplayUnits.meters(0), shape: { type: 'circle', radius: syncplayUnits.meters(0.2) } })
world.shapeCast({
  x: syncplayUnits.meters(-3), y: syncplayUnits.meters(0),
  shape: { type: 'circle', radius: syncplayUnits.meters(0.2) },
  dx: 1, dy: 0,
  maxDistance: syncplayUnits.meters(10),
})
world.closestPoints({ x: syncplayUnits.meters(3), y: syncplayUnits.meters(0) })
world.dispose()
```

## Stable joints

API v1 supports distance, revolute, prismatic, weld, wheel, motor, mouse,
rope, pulley, and gear joints.

<!-- syncplay-example: physics2d-stable-joints -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({ capacity: { bodies: 2, joints: 4 } })
const joints = world.edit((edit) => {
  const first = edit.createBody({ shape: { type: 'circle', radius: syncplayUnits.meters(0.25) } })
  const second = edit.createBody({
    shape: { type: 'box', halfX: syncplayUnits.meters(0.25), halfY: syncplayUnits.meters(0.25) }, x: syncplayUnits.meters(2),
  })
  return {
    distance: edit.createJoint({ type: 'distance', a: first, b: second }),
    revolute: edit.createJoint({ type: 'revolute', a: first, b: second }),
    prismatic: edit.createJoint({ type: 'prismatic', a: first, b: second }),
    weld: edit.createJoint({ type: 'weld', a: first, b: second }),
  }
}).created
world.readJoint(joints.distance)
world.dispose()
```

### Advanced joint inputs

`edit()` also supports wheel, motor, mouse, rope, pulley, and gear joints.
These joints use the existing C++ solver. Both checkpoint routes retain their
definitions, warm impulses, coordinates, and latest reactions.

| Joint | Required input |
| --- | --- |
| `wheel` | Body or world endpoints. Optional suspension spring and angular velocity drive. Use `maxTorque` for the drive. |
| `motor` | Endpoints, `target`, `correctionFactor`, `maxForce`, and `maxTorque`. The correction factor must be in [0, 1]. |
| `mouse` | World endpoint `a`, body endpoint `b`, and `maxForce`. The spring is optional. |
| `rope` | Endpoints and `maxLength`. The row releases when the rope becomes slack. |
| `pulley` | Two body endpoints, ground points, positive `ratio` and `totalLength`, and `mode`. Use `fixedLength` or `maxLength`. |
| `gear` | Two distinct revolute or prismatic joint references, nonzero `ratio`, `ratioUnit`, and `phase`. |

For gear sources of the same type, use `dimensionless`. For a revolute source
`a` and prismatic source `b`, use `worldUnitsPerRadian`. For the reverse order,
use `radiansPerWorldUnit`. A gear break limit requires `breakSource` to select
the source and endpoint. Pulley joints accept `breakForce`, not `breakTorque`.
Unknown fields and invalid values fail the complete edit without changing state.
Telemetry and break events use numeric persistent joint IDs. Resolve an ID to
a current joint handle before you read the joint. A checkpoint restore makes
old handles invalid. A broken joint emits one break event, not one per tick.

<!-- syncplay-example: physics2d-restored-joints -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({
  initialGravity: { x: syncplayUnits.metersPerSecondSquared(0), y: syncplayUnits.metersPerSecondSquared(0) },
  capacity: { bodies: 2, joints: 3 },
})
const gear = world.edit((edit) => {
  const wheel = edit.createBody({ shape: { type: 'circle', radius: syncplayUnits.meters(0.2) }, mask: 0 })
  const rack = edit.createBody({ shape: { type: 'box', halfX: syncplayUnits.meters(0.2), halfY: syncplayUnits.meters(0.2) }, x: syncplayUnits.meters(2), mask: 0 })
  const sourceA = edit.createJoint({
    type: 'revolute', a: { kind: 'world', x: syncplayUnits.meters(0), y: syncplayUnits.meters(0) }, b: wheel,
    drive: { mode: 'velocity', speed: syncplayUnits.radiansPerSecond(2), maxTorque: syncplayUnits.newtonMeters(3) },
  })
  const sourceB = edit.createJoint({
    type: 'prismatic', a: { kind: 'world', x: syncplayUnits.meters(2), y: syncplayUnits.meters(0) }, b: rack,
  })
  return edit.createJoint({
    type: 'gear', sourceA, sourceB, ratio: syncplayUnits.metersPerRadian(2),
    ratioUnit: 'worldUnitsPerRadian', phase: syncplayUnits.meters(0),
  })
}).created
world.step()
if (world.readJoint(gear).type !== 'gear' || world.latest().gearReactions.length !== 1) {
  throw new Error('The native gear or its endpoint reactions are missing')
}
world.dispose()
```

## Checkpoints

<!-- syncplay-example: physics2d-checkpoint -->
```typescript
import * as syncplayUnits from '@series-inc/rundot-syncplay/physics/2d';
import {
  createPhysicsWorld2D,
  initPhysics2D,
} from '@series-inc/rundot-syncplay/physics/2d'

await initPhysics2D()
const world = createPhysicsWorld2D({ capacity: { bodies: 1, joints: 0 } })
world.edit((edit) => edit.createBody({
  shape: { type: 'circle', radius: syncplayUnits.meters(0.5) },
}))
const checkpoint = world.captureCheckpoint()
const digest = world.digest()
world.step()
world.restoreCheckpoint(checkpoint)
if (world.digest() !== digest) throw new Error('Checkpoint mismatch')
world.releaseCheckpoint(checkpoint)
world.dispose()
```

Retained checkpoints stay in WASM. Use `serializeCheckpoint()` only for
portable replay, storage, or late join. Checkpoints and replays from Syncplay 5.x
or earlier storage ABIs are not compatible with Syncplay 6.0 (native C ABI 7, owned
world ABI 8, snapshot format v7 with optional `SY2K` body-key footer);
the destination world rejects incompatible checkpoint bytes without mutating state.

## Fast motion mutations, body keys, and query views

Use direct motion setters (`setGravity`, `applyImpulse`, `applyAngularImpulse`,
`setBodyForce`, `applyForce`, `applyForceAtPoint`, `clearBodyForce`,
`setLinearVelocity`, `setAngularVelocity`, `setBodyTransform`, `setBodyType`,
`setBodyTypes`, `explode`) instead of `edit(replaceBody)` on hot ticks to mutate
body motion without rebuilding shapes or invalidating handles. Attach unique
UTF-8 `key` strings (1–64 bytes) on bodies to resolve them stably across
restores and donor transfers via `resolveKey`, `resolveKeyId`, and `keyOfBody`.

<!-- syncplay-example: physics2d-motion-and-keys -->
```typescript
import {
  createPhysicsQueryView2D,
  createPhysicsWorld2D,
  initPhysics2D,
  meters,
  metersPerSecond,
  metersPerSecondSquared,
  newtonSeconds,
  radians,
} from '@series-inc/rundot-syncplay/physics/2d';

await initPhysics2D();
const world = createPhysicsWorld2D({
  tickRate: 60,
  initialGravity: { x: metersPerSecondSquared(0), y: metersPerSecondSquared(0) },
  capacity: { bodies: 8, joints: 0 },
});
try {
  const ship = world.edit((edit) => edit.createBody({
    key: 'player:1',
    shape: { type: 'circle', radius: meters(0.5) },
    x: meters(0),
    y: meters(0),
  })).created;

  world.setLinearVelocity(ship, { x: metersPerSecond(3), y: metersPerSecond(0) });
  world.applyImpulse(ship, { x: newtonSeconds(1), y: newtonSeconds(0) });
  world.step();

  const motion = world.readMotion(ship);
  const aabb = world.readBodyAabb(ship);
  if (motion.x <= 0 || aabb.maxX <= aabb.minX) {
    throw new Error('Expected updated 2D motion and AABB');
  }

  const queryView = createPhysicsQueryView2D(world);
  const resolved = queryView.resolveKey('player:1');
  if (!resolved || queryView.keyOfBody(resolved.id) !== 'player:1') {
    throw new Error('Expected 2D body key resolution');
  }

  const hit = queryView.castRayClosest({
    x: meters(-5),
    y: meters(0),
    dx: 1,
    dy: 0,
    maxDistance: meters(20),
  });
  if (!hit || hit.bodyId !== resolved.id) {
    throw new Error('Expected closest raycast hit on keyed body');
  }

  world.setBodyTransform(ship, { x: meters(10), y: meters(0), angle: radians(0) });
  if (world.readMotion(ship).teleports !== 1) {
    throw new Error('Expected teleport counter increment');
  }
} finally {
  world.dispose();
}
```

## Installed 2D runtime adapter

For networked rollback, late-join donor transfer, strong SHA-256 state
commitments, `local-only` prediction query views, and optional speculative
`predictionCulling`, use `createPhysicsInstalledRuntimeAdapter2D` with a
`GameCodec2D` (bytes or sections with `createGameByteSection` / `encodeRleBytes`).

<!-- syncplay-example: physics2d-installed-runtime -->
```typescript
import {
  createGameByteSection,
  createPhysicsInstalledRuntimeAdapter2D,
  createPhysicsWorld2D,
  initPhysics2D,
  meters,
  metersPerSecond,
  metersPerSecondSquared,
  readGameByteSectionInto,
} from '@series-inc/rundot-syncplay/physics/2d';
import { kinetixSessionConfigDigest } from '@series-inc/rundot-syncplay/core/runtime';

await initPhysics2D();
const sessionConfigBytes = new Uint8Array([2, 0, 1]);
const identity = {
  abiVersion: 1 as const,
  tickRate: 60 as const,
  inputSchemaId: 'doc.2d.input.v1',
  stateSchemaId: 'doc.2d.state.v1',
  deterministicVersion: '1.0.0',
  engineIdentityHash: kinetixSessionConfigDigest(sessionConfigBytes),
  stateDigestDomain: 'syncplay.state-report/2' as const,
};

interface GameState {
  readonly score: number;
}

const world = createPhysicsWorld2D({
  tickRate: 60,
  initialGravity: { x: metersPerSecondSquared(0), y: metersPerSecondSquared(0) },
  capacity: { bodies: 8, joints: 0, checkpoints: 16 },
});
const ship = world.edit((edit) => edit.createBody({
  key: 'ship',
  shape: { type: 'circle', radius: meters(0.5) },
  x: meters(0),
  y: meters(0),
})).created;

const lease = createPhysicsInstalledRuntimeAdapter2D<GameState, Record<string, never>, never, { readonly score: number; readonly frame: bigint }>({
  identity,
  sessionConfigBytes,
  world,
  worldOwnership: 'borrowed',
  expectedInitialPhysicsDigest: world.digest(),
  checkpointBudget: { maxLiveCheckpoints: 16, maxAdvanceBatch: 4, importScratch: 2 },
  decodeCommand: () => { throw new Error('Unused command'); },
  createInitialGameState: () => Object.freeze({ score: 0 }),
  gameCodec: {
    kind: 'sections',
    maxSections: 1,
    maxSectionBytes: 64,
    maxTotalBytes: 64,
    encode(game) {
      const bytes = new Uint8Array(4);
      new DataView(bytes.buffer).setUint32(0, game.score, true);
      return [createGameByteSection(bytes)];
    },
    decode(_frame, sections) {
      const bytes = new Uint8Array(4);
      readGameByteSectionInto(sections[0]!, bytes, 0, 0, 4);
      return Object.freeze({ score: new DataView(bytes.buffer).getUint32(0, true) });
    },
  },
  stepGameState({ world: w, game }) {
    const id = w.resolveKeyId('ship');
    if (id !== undefined) {
      w.setLinearVelocity(w.resolveBody(id), { x: metersPerSecond(2), y: metersPerSecond(0) });
    }
    w.step();
    return Object.freeze({ score: game.score + 1 });
  },
  project(game, physics) {
    return Object.freeze({ score: game.score, frame: physics.info().frame });
  },
});

const saved0 = lease.runtime.capture();
const [adv] = lease.runtime.advance([{ frame: 1, inputs: [{}], commands: [], checksum: true }]);
const projection = lease.runtime.project?.(adv!.checkpoint);
if (!projection || projection.score !== 1 || projection.frame !== 1n || ship.id <= 0) {
  throw new Error('Unexpected installed 2D runtime state');
}
lease.runtime.restore(saved0);
lease.runtime.release(adv!.checkpoint);
lease.runtime.release(saved0);
await lease.dispose();
world.dispose();
```

## Debug wireframe overlay

Use `createPhysicsDebugOverlay2D` to inspect body wireframes, active contacts,
and joints deterministically without mutating simulation state.

<!-- syncplay-example: physics2d-debug-overlay -->
```typescript
import {
  createPhysicsDebugOverlay2D,
  createPhysicsWorld2D,
  initPhysics2D,
  meters,
} from '@series-inc/rundot-syncplay/physics/2d';

await initPhysics2D();
const world = createPhysicsWorld2D({ capacity: { bodies: 4, joints: 2 } });
try {
  world.edit((edit) => {
    const a = edit.createBody({
      key: 'box-a',
      shape: { type: 'box', halfX: meters(0.5), halfY: meters(0.5) },
      x: meters(0),
      y: meters(0),
    });
    const b = edit.createBody({
      key: 'circle-b',
      shape: { type: 'circle', radius: meters(0.5) },
      x: meters(2),
      y: meters(0),
    });
    edit.createJoint({ type: 'distance', a, b });
  });
  const overlay = createPhysicsDebugOverlay2D(world);
  if (overlay.shapes.length !== 2 || overlay.joints.length !== 1) {
    throw new Error('Unexpected 2D debug overlay counts');
  }
} finally {
  world.dispose();
}
```

## World method reference

| Method | Purpose |
| --- | --- |
| `edit()` | Apply one atomic body, fluid, and joint edit. |
| `step()` | Advance one fixed world tick. |
| `setGravity()` | Update world gravity deterministically between steps. |
| `applyImpulse()` | Apply a world-space linear impulse (and optional world contact point) to a dynamic body. |
| `applyAngularImpulse()` | Apply an angular impulse to a dynamic body. |
| `setBodyForce()` | Set persistent world-space force and torque on a dynamic body. |
| `applyForce()` | Add a one-tick world-space force and torque to a dynamic body. |
| `applyForceAtPoint()` | Add a one-tick force at a world point, computing torque from the body position. |
| `clearBodyForce()` | Clear persistent force and torque on a body. |
| `setLinearVelocity()` | Set linear velocity directly without rebuilding the body. |
| `setAngularVelocity()` | Set angular velocity directly without rebuilding the body. |
| `setBodyTransform()` | Move or rotate a body directly, optionally incrementing its `teleports` counter. |
| `setBodyType()` | Switch a single body between `'static'`, `'kinematic'`, and `'dynamic'`. |
| `setBodyTypes()` | Atomically switch body types for a batch of handles. |
| `explode()` | Apply deterministic radial falloff impulses to bodies within a radius. |
| `readBody()` | Read full body state (including optional `key`) with a current handle. |
| `readMotion()` | Read lightweight pose, velocity, sleep, and teleport state without decoding shapes. |
| `readBodyAabb()` | Read the native world-space AABB (`minX`, `minY`, `maxX`, `maxY`) for a body. |
| `writeBodyPosesInto(poses, ids)` | Copy x, y, angle and stable IDs into reusable arrays. See [batch presentation](SYNCPLAY-PRESENTATION.md). |
| `writeBodyMotionInto(poses, velocities, ids, status, teleports, keys?)` | Copy full 2D motion rows (poses, velocities, IDs, status flags, teleport counters, and optional body keys) in one native call. |
| `writeCheckpointBodyMotionInto(checkpoint, poses, velocities, ids, status, teleports)` | Copy full 2D motion rows directly from a retained checkpoint without restoring the live world. |
| `readJoint()` | Read joint state with a current handle. |
| `readFluid()` | Read a bounded fluid region with a current handle. |
| `resolveBody()` | Resolve a stable body ID to a current handle. |
| `resolveKey()` | Resolve a body `key` string to its current handle, or `undefined`. |
| `resolveKeyId()` | Resolve a body `key` string to its stable `PhysicsBodyId2D`, or `undefined`. |
| `keyOfBody()` | Return the body `key` string for a stable body ID, or `undefined`. |
| `resolveJoint()` | Resolve a stable joint ID to a current handle. |
| `resolveFluid()` | Resolve a stable fluid ID to a current handle. |
| `latest()` | Read the outputs from the latest step. |
| `raycast()` | Return ordered ray hits. |
| `raycastBatch()` | Execute a batch of raycasts in deterministic order. |
| `castRayClosest()` | Return only the closest raycast hit, or `undefined`. |
| `overlap()` | Return ordered IDs for overlapping bodies. |
| `overlapContacts()` | Return ordered manifold contacts for overlapping bodies. |
| `shapeCast()` | Return ordered swept-shape hits. |
| `closestPoints()` | Return ordered closest-point results. |
| `captureCheckpoint()` | Capture complete state in the native checkpoint ring. |
| `restoreCheckpoint()` | Restore a retained checkpoint and return its frame. |
| `serializeCheckpoint()` | Copy one retained checkpoint to portable bytes (including `SY2K` key footer when keyed). |
| `restore()` | Restore portable bytes atomically and return the restored frame. |
| `releaseCheckpoint()` | Release one retained checkpoint. |
| `checkpointInfo()` | Read frame and live counts of a retained checkpoint without restoring it. |
| `checkpointLatest()` | Read contacts and joint/fluid outputs of a retained checkpoint without restoring it. |
| `digest()` | Return the deterministic 64-bit native-world digest (folding live body keys when present). |
| `digestCheckpoint()` | Return the deterministic 64-bit digest of a retained checkpoint. |
| `strongDigest()` | Return the 32-byte SHA-256 strong digest of the live world. |
| `strongDigestCheckpoint()` | Return the 32-byte SHA-256 strong digest of a retained checkpoint. |
| `info()` | Read backend, frame, settings, counts, and capacities. |
| `dispose()` | Release the world and its native resources. |

## Feature scope

Syncplay 6.0 2D physics supports body shapes, joints, filters,
triggers, sensors, pair events, pair manifolds, time-of-impact queries, body
CCD, bounded fluids, particle fluids, submerged geometry, and compound
authoring tools. Owned compound bodies are not part of this API. See the
[Syncplay 6.0 Migration Guide](SYNCPLAY-MIGRATION.md) when upgrading from 5.x.


## Measurement units and constructors

The 2D physics API provides SI measurement types and constructors:
- `CubicMeters`
- `Dimensionless`
- `FrameGravity`
- `FrameVelocity`
- `Hertz`
- `KilogramMetersSquared`
- `Kilograms`
- `KilogramsPerCubicMeter`
- `KilogramsPerSquareMeter`
- `Meters`
- `MetersPerRadian`
- `MetersPerSecond`
- `MetersPerSecondSquared`
- `NewtonMeterSeconds`
- `NewtonMeterSecondsPerRadian`
- `NewtonMeters`
- `NewtonSeconds`
- `NewtonSecondsPerMeter`
- `Newtons`
- `NewtonsPerMeter`
- `PerSecond`
- `PerSecondSquared`
- `PhysicsVertex2D`
- `Quantity`
- `Radians`
- `RadiansPerMeter`
- `RadiansPerSecond`
- `Seconds`
- `SquareMeters`
- `SquareMetersPerSecondSquared`
- `Turns`
- `TurnsPerSecond`
- `UnitVector2`
- `cubicMeters`
- `frameGravity`
- `frameVelocity`
- `gravityToFrame`
- `gravityToSeconds`
- `hertz`
- `kilogramMetersSquared`
- `kilograms`
- `kilogramsPerCubicMeter`
- `kilogramsPerSquareMeter`
- `meters`
- `metersPerRadian`
- `metersPerSecond`
- `metersPerSecondSquared`
- `newtonMeterSeconds`
- `newtonMeterSecondsPerRadian`
- `newtonMeters`
- `newtonSeconds`
- `newtonSecondsPerMeter`
- `newtons`
- `newtonsPerMeter`
- `perSecond`
- `perSecondSquared`
- `radiansPerMeter`
- `radiansPerSecond`
- `seconds`
- `squareMeters`
- `squareMetersPerSecondSquared`
- `turns`
- `turnsPerSecond`
- `velocityToFrame`
- `velocityToSeconds`
