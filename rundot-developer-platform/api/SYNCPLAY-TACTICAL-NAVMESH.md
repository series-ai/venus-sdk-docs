# Syncplay: Tactical Navmesh

The tactical navmesh gives fast, deterministic path queries and seat-bot steering on a
cooked navmesh. It has two kernels: a WASM kernel and a TypeScript twin. For the same
inputs, the two kernels give the same bits. Use it for many bots (for example 64 seat bots
in a siege match) that plan paths often.

The entry is `@series-inc/rundot-syncplay/tactical-navmesh`. It is separate from the
package root, so the kernel does not enter your core chunk. To cook a navmesh, read
[Pathfinding](SYNCPLAY-PATHFINDING.md).

***

## The pattern

```
cook a navmesh                 (once, from level data)   cookDeterministicNavmesh
compile it                     (once)                    compileTacticalNavmesh
load a kernel                  (once)                    loadTacticalAiWasm / loadTacticalTsKernel
make a query                   (once)                    createTacticalNavmeshQuery
each frame: write sim state    (masks, obstacles, poses) regionPassMasks, syncObstacles, setAgentPose
each frame: plan and steer     (bots that are due)       navigateAgent / steer
```

```ts
import {
  compileTacticalNavmesh,
  createTacticalNavmeshQuery,
  loadTacticalAiWasm,
  teamPassBit,
} from '@series-inc/rundot-syncplay/tactical-navmesh';

const compiled = compileTacticalNavmesh(cookedNavmesh);
const query = createTacticalNavmeshQuery(compiled, {
  kernel: await loadTacticalAiWasm(),
  maxAgents: 64,
  filters: [{ passBits: teamPassBit(0) }, { passBits: teamPassBit(1) }],
  obstacles: { inflate: 0.5 },
});
```

The per-frame calls (`navigateAgent`, `steer`, `syncObstacles` with an unchanged list,
`agentPathBlocked`) allocate no JavaScript heap on the WASM kernel.

***

## Filters and regions

A filter slot holds the profile of one kind of agent: its team bits (`passBits`), the areas
and polygon flags that it does not enter, its clearance, and its area costs.

A region is a set of polygons that you name when you cook the navmesh (for example a gate
or a wall breach). Write `query.regionPassMasks[compiled.regionIndex(id)]` from sim state
each frame. A polygon in a region passes a filter when the region mask and the filter
`passBits` share a bit.

***

## Runtime obstacles

A runtime obstacle blocks a footprint of the navmesh while the match runs: a barricade, a
siege engine, a redoubt. The compiled navmesh does not change. The query cuts each polygon
under an obstacle into convex free pieces and links them. The cut is exact: it follows the
edges of the footprint at any yaw, with no lattice. Both kernels read the same cut.

Turn the feature on with the `obstacles` option:

| Option | Default | Rule |
|---|---|---|
| `maxObstacles` | 64 | The most obstacles that the set holds. |
| `inflate` | 0 | Grow every footprint by this distance on each side. Use the agent radius. |
| `maxPieces` | 4096 | The most pieces in the cut. |
| `maxOverlayLinks` | 16384 | The most links in the cut. |

An obstacle is `{ id, shape, passBits }`:

- `id`: a uint32, unique in the set.
- `shape`: `{ kind: 'box', x, y, halfX, halfY, yaw }` or `{ kind: 'convex', points }`, in
  navmesh coordinates. `inflate` grows a box or a convex shape with square corners.
- `passBits` (default 0): the teams that walk through it. A redoubt of team 1 is
  `teamPassBit(1)`. `0xffffffff` is refused (`TACTICAL_NAV_OBSTACLE_INVALID`): it is the
  mask of free space in the cut. Leave out an obstacle that every team walks through.

To steer with obstacles, set `steering.maxStep`: the largest distance that an agent moves in
one tick for a move vector of length 1 (its speed times the tick time). Steering checks the
step of each tick against the footprints. `navigateAgent` and `steer` throw
`TACTICAL_NAV_STEERING_INVALID` without it; `findPath` and `findPaths` do not need it.

```ts
// Each frame, before the bots plan: make the set equal to the sim state.
const changed = query.syncObstacles(obstaclesFromSim(state));
if (changed > 0) {
  // Replan only the bots whose cached path crosses a new obstacle.
  for (let agent = 0; agent < 64; agent += 1) {
    if (query.agentPathBlocked(agent)) query.navigateAgent(agent, filterOf(agent), 64);
  }
}
```

| Method | Result |
|---|---|
| `syncObstacles(list)` | Makes the set equal to `list`. The order of `list` has no effect. Returns the count of base polygons whose cut or links changed, or 1 when only the footprint table changed (an obstacle in a gap between polygons). 0: no change. |
| `setObstacle(obstacle)` | Adds or replaces one obstacle. |
| `removeObstacle(id)` | Removes one obstacle. An unknown id throws. |
| `obstacleDigest()` | A 32-bit hex hash (four FNV-1a lanes over 32-bit words) of the cut and the footprint table that the kernel accepted last. Equal sets give equal digests on every peer and kernel. |
| `agentPathBlocked(agent)` | True when the cached path of the agent crosses an obstacle that blocks its filter. |

This full program puts a redoubt of team 0 across a field. Team 0 walks through it. Team 1
gets no path:

<!-- syncplay-example: tactical-navmesh-redoubt -->
```ts
import { cookDeterministicNavmesh } from '@series-inc/rundot-syncplay/browser';
import {
  compileTacticalNavmesh,
  createTacticalNavmeshQuery,
  loadTacticalAiWasm,
  teamPassBit,
} from '@series-inc/rundot-syncplay/tactical-navmesh';

// A field of two 10 m squares that share the edge x = 10.
const square = (id: string, x0: number) => ({
  id,
  vertices: [
    { x: x0, y: 0, z: 0 },
    { x: x0 + 10, y: 0, z: 0 },
    { x: x0 + 10, y: 10, z: 0 },
    { x: x0, y: 10, z: 0 },
  ],
});
const compiled = compileTacticalNavmesh(cookDeterministicNavmesh({
  id: 'field',
  polygons: [square('a', 0), square('b', 10)],
  links: [{ from: 'a', to: 'b', bidirectional: true }],
}));
const query = createTacticalNavmeshQuery(compiled, {
  kernel: await loadTacticalAiWasm(),
  maxAgents: 4,
  filters: [{ passBits: teamPassBit(0) }, { passBits: teamPassBit(1) }],
  obstacles: { inflate: 0.5 },
});

// The redoubt of team 0 crosses the full field.
query.syncObstacles([
  { id: 1, shape: { kind: 'box', x: 10, y: 5, halfX: 1, halfY: 5, yaw: 0 }, passBits: teamPassBit(0) },
]);
const from = { x: 2, y: 5 };
const to = { x: 18, y: 5 };
if (query.findPath(from, to, { filter: 0 }).status !== 'found') {
  throw new Error('Team 0 must walk through its redoubt');
}
if (query.findPath(from, to, { filter: 1 }).status !== 'not-found') {
  throw new Error('The redoubt must block team 1');
}
query.dispose();
```

{% hint style="info" %}
**Rollback and late join.** The cut is not in a snapshot. It is a pure function of the
obstacle set. Derive the list from sim state and call `syncObstacles` every frame (or after
a restore). Any order of changes, a replay, and a late joiner get the same bytes.
{% endhint %}

{% hint style="warning" %}
**Errors are loud.** An unknown key in the `obstacles` option, or a bad option value, throws
`TACTICAL_NAV_OBSTACLE_OPTIONS_INVALID`. A bad obstacle throws `TACTICAL_NAV_OBSTACLE_INVALID`. A repeated id in
one list throws `TACTICAL_NAV_OBSTACLE_DUPLICATE`. A full set or a full cut throws
`TACTICAL_NAV_OBSTACLE_CAPACITY` and keeps the set and the cut as they were: increase the
capacity option. The calls throw `TACTICAL_NAV_OBSTACLES_DISABLED` when the query has no
`obstacles` option. A change throws `TACTICAL_NAV_OVERLAY_INVALID` when the cut buffers in
`query.workspace` hold bad values (game code wrote to them); the set, the cut and the digest
then stay as they were. All are `SyncplayError` with that `code`.
{% endhint %}

**Behavior to know:**

- A start or goal inside a blocked footprint is off the mesh. Set `project: true` (or the
  `TACTICAL_QUERY_PROJECT` flag) to move it to the nearest free piece.
- `startPolygon` and `goalPolygon` of a result can be a piece id (`polygonCount` or more)
  when the point is on a cut polygon.
- The `'legacy'` path mode does not avoid obstacles. Use the default funnel mode.
- A rotated box makes a few more pieces than a box with yaw 0 (about 6 for a box inside
  one polygon), so a query on many rotated obstacles costs a little more.
- A change of the set allocates JavaScript heap (the cut of the changed polygons). Ticks
  with no change allocate none.
- A link with no shared edge (a jump link) ends at one point. The path reaches that point on
  a straight line from its last corner. The search finds that corner and skips the link when
  the line crosses a footprint that blocks the filter (agent radius included through
  `inflate`), on any polygon or in a gap between polygons. A gap that the line clears stays
  open. From a cut polygon the link starts at the piece that holds the polygon centroid.
- A filter with `passBits: 0` walks the free pieces of a cut polygon. Only footprints block it.
- The step of one tick (the move times `maxStep`) never enters or crosses a footprint that
  blocks the filter, in a polygon or in a gap between linked polygons. When it would,
  steering drops the separation push; when the path move alone still would, the step stops
  at the footprint edge (or the agent stands, when its search failed). A footprint that
  holds the agent does not count, so the agent walks out of it. Separation does not stop at
  the static edges of the navmesh; that is not a change.
- `agentPathBlocked` uses the pass rule of the search: a point of the path is blocked when
  the pass bits that all footprints over it share have no bit of the filter. When the start
  was moved to a free piece (`project`), only the exit from the start footprint is free; a
  footprint that grows over the next path point blocks the path.
- The cut buffers in `query.workspace` are for reading. The kernels read a copy that the
  query checks after each change, so a write to the buffers has no effect on a query.
  `obstacleDigest()` hashes each overlay when the kernel accepts it, so a write to the
  buffers does not change the digest either.

- A slot keeps its last search result. On a navmesh with polygon costs (no
  `mergeGridCells`), a search with the same start polygon, goal polygon, filter, flags and
  node limit, and no change of region masks, filters or obstacles since, reads that result
  and gives the same output. A change of any of these starts a new search.

**Cost (Apple M-series, Node 24, castle map, 64 bots, plan every 6 ticks, 40 obstacles,
one move every 12 ticks, every third obstacle rotated):** a change costs about 0.1 to
0.5 ms on the main thread. A tick costs less than 0.5 ms mean on the WASM kernel on every
castle navmesh (merged and unmerged). The TypeScript kernel costs about 0.3 to 0.7 ms a
tick; use the WASM kernel when the budget is tight. The numbers for each navmesh are in the
Syncplay optimization log.
