# Syncplay: multi-threaded 3D physics <a id="3d-physics-threads"></a>

Syncplay can run the solver of your 3D physics on several CPU cores. Use it when a large number of
awake bodies makes the physics step too slow, for example a collapse of 1,000 boxes on a phone.

The results do not change. A world gives the same digest with 0, 1, 3 or 4 worker threads, so lockstep
multiplayer, rollback and late join work as before, also when the players use different thread counts.

> **Rollout.** Threads need support in the RUN CLI, the RUN hosting and the RUN apps. That support ships in their
> next releases. Until a player's app has it, `physicsThreadsStatus3D().threads` is `0` and the game runs on one
> thread with the same results. You can opt in and ship now: nothing breaks when threads are not available.

## When threads help

| Scene (Galaxy S23 Ultra, 30 Hz, 4 substeps) | One thread, step p95 | 4 workers, step p95 |
| --- | --- | --- |
| 1,000 awake boxes collapse | 11.1 ms | 7.2 ms |
| 1,500 awake boxes collapse | 18.7 ms | 10.7 ms |
| 400 three-slat crates collapse | 12.6 ms | 8.4 ms |

Threads help only when many bodies are awake and touching. A scene with few awake bodies has little work to
share, and it stays as fast as before. Measure your own scene: the stack stress test in
`packages/syncplay/bench/` (`stack-stress.mjs`, `stack-stress-browser.html`) runs on any device.

## Turn threads on

Do all three steps.

1. Opt the game in. In `game.config.json`, set:

   ```json
   { "crossOriginIsolation": true }
   ```

   The RUN hosting then serves your game as a cross-origin isolated page. See [Rules for an opted-in game](#rules).

2. Register the threads build and ask for threads when you initialize physics:

<!-- syncplay-example: physics3d-threads-init -->
```ts
import { initPhysics3D, physicsThreadsStatus3D } from '@series-inc/rundot-syncplay/physics/3d';
import { registerPhysicsThreadsArtifact } from '@series-inc/rundot-syncplay/physics/3d/threads';

registerPhysicsThreadsArtifact();
await initPhysics3D({ threads: 3 });

// 3 when the threads run; 0 when this page or device cannot run them (same results, one thread).
console.log(physicsThreadsStatus3D().threads);
```

   `threads` is the number of worker threads, from 1 to 7. Use 3. On the S23, 3 and 4 workers measured best,
   and 6 or more measured slower. The calling thread also does work, so 3 workers use 4 cores.

3. Deploy with the RUN CLI as usual. The threads build ships as its own file (`physics-threads.wasm` and a
   worker module); a game that does not import `physics/3d/threads` does not include them.

## Where threads run

| Place | Threads |
| --- | --- |
| RUN Android app (Android System WebView with multi-profile support) | Yes, when the app can give the game its own WebView storage |
| RUN iOS app (iOS 16.4 and later) | Yes |
| run.world in a desktop or mobile browser | No |
| Packaged (offline) games | No |
| Any other place | No |

An opted-in game gets threads only in its own browser storage, so that no other game can read its cookies. The
Android app keeps at most 2 games in their own storage at a time (1 on a phone with 4 GB of memory or less). A
game that opens when that limit is full runs on one thread.

Where threads cannot run, `initPhysics3D({ threads })` loads the one-thread build, and the game runs with the
same results. Do not branch your game logic on the thread count.

## Rules for an opted-in game <a id="rules"></a>

An opted-in game gets its own isolated web origin. These rules then apply:

- **Every file from another server needs CORS or CORP.** The page sends `Cross-Origin-Embedder-Policy:
  require-corp`. Files from your own game and from the RUN shared library CDN work. Images and audio from
  Cloudinary or Google Cloud Storage need `crossorigin="anonymous"` on the `<img>` or `<audio>` tag, or a
  `fetch()`. Three.js loaders already set it. A file that breaks this rule fails to load, and the browser
  console names it.
- **No browser storage.** `localStorage`, `sessionStorage`, `indexedDB` and `document.cookie` lose player
  progress and do not sync between devices. Use `RundotGameAPI.appStorage`. The CLI preflight fails the deploy
  of an opted-in game when its own code uses them (`storage-blocked-apis`). Every file in `src/` counts as your
  code. A project without `src/` gets a warning for library code (a `lib/` or `vendor/` folder, a `.min.js`
  file), and its `node_modules` is not checked. The uploaded build gets a warning too, because the RUN SDK and
  other libraries can use browser storage for their own data.
- **No Service Workers.** The app and the hosting refuse them.
- **No navigation away from your game.** The app blocks a page load from another origin.
- **Worker scripts go in your build.** Keep every Worker script in the files your build uploads (the threads
  build already is). A Worker script that you upload to the RUN CDN assets separately does not get the headers a
  cross-origin isolated page needs, so it does not start.
- **Stay on your game's page.** Threads need the first load of your game page. A navigation inside the game to
  another page, even of your own game, loads that page without threads.

## Errors

| Code | Meaning | What to do |
| --- | --- | --- |
| `physics.threads-invalid` | `threads` is not an integer from 1 to 7, or it was combined with the profile build, `wasmUrl` or `wasmBytes`. | Fix the options. |
| `physics.threads-not-registered` | `threads` was set, but `registerPhysicsThreadsArtifact()` did not run first. | Call it before `initPhysics3D`. |
| `physics.threads-start-failed` | The page could run threads, but a worker did not start (for example a blocked worker file). The started workers are stopped. | Retry with `initPhysics3D()` (one thread), and report the error. |
| `physics.threads-conflict` | A later or concurrent `initPhysics3D` call asked for another thread count than the first call. | Initialize once, or pass the same `threads` value (or none) in every call. |
| `physics.threads-fault` | A physics task failed (for example the world ran out of memory) or WebAssembly code trapped during a physics call. This includes WebAssembly code of your game that runs inside a physics call, such as in a `world.edit()` callback: physics cannot tell that trap from its own. Threaded physics stops, and every later physics call throws this code. | Show an error and reload the page. The physics instance stays stopped until the page loads again. After the reload, the player can rejoin the session (late join restores the world from another player). |

A one-thread game reports a world failure as `physics.world-needs-restore`, and a checkpoint restore recovers
it. A threaded game cannot recover in place, because a failed task can leave the shared memory in an unknown
state, so it stops instead. These failures are rare: they need a world that runs out of memory or an engine
fault.

## Check isolation

In the browser console of your game, `crossOriginIsolated` is `true` when the page can run threads. If it is
`false` in the RUN app:

- Check that `game.config.json` has `"crossOriginIsolation": true` and that you deployed after the change.
- On Android, update Android System WebView from the Play Store.
- Check that no file breaks the CORS or CORP rule (the console names it).
