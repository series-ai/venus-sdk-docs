# Playable API

The Playable API (`RundotGameAPI.playable`) provides lifecycle hooks, progression telemetry, and conversion call-to-action (CTA) mechanics for games executing inside user acquisition (UA) playables, ad-network wrappers, and lightweight promotional harnesses.

***

## Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Check if running in a playable harness
if (RundotGameAPI.playable.isPlayable()) {
  // Track milestone
  RundotGameAPI.playable.milestone('level_1_started')

  // Listen for pre-save snapshots
  const unsubscribe = RundotGameAPI.playable.onPreSave(async () => {
    await saveGameState()
  })

  // Trigger conversion CTA on tap or level victory
  ctaButton.addEventListener('click', async () => {
    const result = await RundotGameAPI.playable.cta({
      action: 'install',
      params: { campaign: 'spring_promo' }
    })
    if (result.completed) {
      console.log('Player engaged with CTA')
    }
  })

  // Signal experience completion
  async function onGameOver(won: boolean, score: number) {
    await RundotGameAPI.playable.complete({
      result: won ? 'win' : 'lose',
      score,
      level: 1
    })
  }
}
```

***

## The conversion gate (one call)

Put the gate wherever your game needs it: the end of Level 1, Campaign 3, Puzzle 6. At that point, call `cta()` once with a `prompt` and, if the next session should open somewhere specific, `resumeParams`. The host then shows the exit for the campaign at once (for example, an email field that says "Enter your email to get a link to Puzzle 7"). Do not show your own gate screen first.

```typescript
const { capabilities } = RundotGameAPI.system.getEnvironment()

async function onPuzzleSixSolved() {
  if (!capabilities.ctaGate) {
    showOwnGateScreen() // older host: your screen, then cta() from its button
    return
  }
  const result = await RundotGameAPI.playable.cta({
    action: 'continue',
    prompt: { nextLabel: 'Puzzle 7', continueLabel: 'Play Puzzle 7', currentLabel: 'Puzzle 6' },
    resumeParams: { puzzle: '7' },
  })
  if (result.gate !== 'shown') showOwnGateScreen()
  // If the player closes the host sheet, show a locked end frame with a button that calls cta() again.
}
```

- `cta()` resolves as soon as the host shows its sheet. It does not wait for the player.
- The host never assumes episodes or levels: all of its copy comes from your labels, or is neutral.
- `resumeParams` reach every resume link (email, text, browser, app install). Reserved launch keys (`cv`, `t`, `a2hs`, `iab`, and keys that start with `deep_link_`, `af_`, `utm_`, or `_`) are dropped. Notification keys (`key`, `roomId`, `payload`, `url`, `uri`, `body`, `title`, `sourceType`, `contentId`, `commentId`, `contentTitle`, `parentCommentId`) are also dropped, because the RUN app cannot send them to a game that is already open. Together with the launch parameters, the target can have at most 16 keys, 64 characters per key, 512 characters per value, and 2 KB in total. A target over these limits is not used: the next session opens with the launch parameters.
- If your game resumes from its own saved state (`onPreSave`), you can omit `resumeParams`.

***

## Methods

| Method | Returns | Description |
|---|---|---|
| `isPlayable()` | `boolean` | Returns `true` if the game is executing inside an ad-network or playable conversion wrapper. |
| `cta(options?)` | `Promise<PlayableCtaResult>` | Triggers the host's conversion CTA flow (e.g. Add to Home Screen, app store redirect, email capture, or browser escape). |
| `complete(outcome?)` | `Promise<void>` | Signals that the playable experience is complete, prompting the host to present an end card or timeout screen. |
| `milestone(name, params?)` | `void` | Logs an in-game progression milestone for UA marketing analytics (e.g. `'tutorial_done'`, `'boss_reached'`). |
| `onPreSave(hook)` | `() => void` | Registers an async callback executed immediately before the host captures a save-state snapshot. Returns an unregister function. |

***

## Data Types

### `PlayableCtaOptions`

```typescript
interface PlayableCtaOptions {
  /** Optional destination or action target override. */
  readonly targetUrl?: string
  /** Action name if multiple CTAs exist (e.g. 'install', 'continue', 'share'). */
  readonly action?: string
  /** Arbitrary key-value payload to attach to the CTA intent. */
  readonly params?: Record<string, string>
  /** Present: the host shows its own gate at once. Use only when capabilities.ctaGate is true. */
  readonly prompt?: PlayablePrompt
  /** Launch params the next session opens with, e.g. { puzzle: '7' }. */
  readonly resumeParams?: Record<string, string>
}

interface PlayablePrompt {
  /** What the gate unlocks: "Episode 2", "Level 2", "Puzzle 7". */
  readonly nextLabel?: string
  /** Button text for continuing elsewhere: "Watch Episode 2", "Play Puzzle 7". */
  readonly continueLabel?: string
  /** What the player just finished, for error copy: "Episode 1". */
  readonly currentLabel?: string
  readonly title?: string
  readonly body?: string
}
```

### `PlayableCtaResult`

```typescript
interface PlayableCtaResult {
  /** Whether the host handled the CTA. */
  readonly completed: boolean
  /** 'shown' when the host rendered its own gate for a prompt; absent on older hosts. */
  readonly gate?: 'shown'
}
```

### `PlayableOutcome`

```typescript
type PlayableResult = 'win' | 'lose' | 'timeout' | 'complete'

interface PlayableOutcome {
  /** Final state outcome of the playable session. */
  readonly result?: PlayableResult
  /** Final score achieved by the player. */
  readonly score?: number
  /** Level index or identifier reached. */
  readonly level?: number | string
  /** Arbitrary telemetry metadata. */
  readonly metadata?: Record<string, unknown>
}
```

### `PreSaveHook`

```typescript
type PreSaveHook = () => Promise<void> | void
```

***

## Best Practices

- **Flush state on `onPreSave`:** Game engines (Phaser, Three.js, Godot, Pixi) should serialize in-memory caches to `appStorage` or local state when `onPreSave` fires so save snapshots capture accurate state.
- **Milestones for funnel analysis:** Emit milestones at major funnel checkpoints (tutorial start, first attack, stage complete) so ad networks can optimize bidding.
- **Clean up listeners:** Always invoke the function returned by `onPreSave` during scene teardown to prevent memory leaks across scene transitions.

***

## Ad-network playables (Google, Meta, Unity)

You can compile any eligible RUN game into a self-contained, offline interactive ad bundle for **Google Ads App Campaigns**, **Meta App Promotion**, and **Unity Ads** without editing `vite.config.ts` or `package.json`.

### Zero-config build

Projects that already include `rundotGameLibrariesPlugin` automatically detect Vite's playable modes:

```bash
npx vite build --mode playable-google --outDir dist-playable/google
npx vite build --mode playable-meta   --outDir dist-playable/meta
npx vite build --mode playable-unity  --outDir dist-playable/unity
```

In playable mode, the plugin:
- Swaps `@series-inc/rundot-game-sdk/api` to the target-specific offline entry (`@series-inc/rundot-game-sdk/playable-google`, `@series-inc/rundot-game-sdk/playable-meta`, or `@series-inc/rundot-game-sdk/playable-unity`), bundling only that network's driver and tree-shaking out RPC, Playground, MockOverlay, Firebase, and foreign ad-network bridges. (`@series-inc/rundot-game-sdk/playable-network` remains available for direct multi-network callers.)
- Bundles assets offline: `public/` relative URLs are inlined as `data:` URIs on Meta/Unity (or kept inside the archive on Google), `rundot/liveops.config.json` is inlined when present, and all external network calls are forbidden. Files in `public/cdn-assets/` are packed only when you list them in `playable.cdnAssets` (see [Pack CDN assets](#pack-cdn-assets)).
- Validates that the final bundle contains the target network's executable CTA call (including a literal non-aliased `mraid.open(` call for Unity Ads, which survives minification) and contains no foreign network bridge references.
- Writes a `playable-report.json` summary next to the artifact.

> **Upgrading from an older SDK build?** Previously staged playable artifacts built before per-network entrypoints bundled all three drivers and could minify Unity's `mraid.open(` call. Rebuild each network artifact with the updated SDK (`vite build --mode playable-<network>`) before submitting.

### Pack CDN assets

A playable has no CDN. By default, the build leaves out `public/cdn-assets/`, because it can be large. List the files that the ad uses:

```ts
// vite.config.ts
rundotGameLibrariesPlugin({
  playable: {
    cdnAssets: ['sheets/sheet_02_snacks.webp', 'rooms/*.webp'],
  },
})
```

- Write each pattern relative to `public/cdn-assets/`. `*` and `?` match inside one path segment. `**` matches across segments. A folder name packs all files in that folder.
- A pattern that matches no file stops the build with an error that names the pattern.
- Meta and Unity put each file in the runtime asset map as a `data:` URI. Google puts each file in the ZIP at `cdn-assets/<path>`.
- Load each file through the CDN API with the same path that you use on RUN: `RundotGameAPI.cdn.resolveAssetUrl('sheets/sheet_02_snacks.webp')` or `resolveAssetUrls([...])`.
- `playable-report.json` lists the packed files in `packedCdnAssets`. When the artifact is larger than the network limit, the build error lists the 5 largest assets.

When the game asks for a CDN file that the build did not pack:

- `resolveAssetUrl` rejects with `PLAYABLE_OFFLINE`, and `resolveAssetUrls` returns `status: 'error'` for that path. Keep a fallback in the game.
- The console shows `[RUN:playable] unpacked CDN asset cdn-assets/<path>` one time for each path.
- `window.__RUNDOT_PLAYABLE__.missingCdnAssets` lists each path.
- `rundot marketing preview` shows a red banner over the ad with each path, and adds a line to the preview log. Add the paths to `cdnAssets` and build again.

### Game code that checks asset paths

On Meta and Unity, the build changes `./path` string literals in JavaScript that point to `public/` files into `data:` URIs. This includes object properties such as `{ url: './images/room.webp' }`. If your code checks the format of these strings, set `publicAssets.rewriteScriptUrls: false`. The strings then stay as written, and the files stay in the runtime asset map. Load them with `RundotGameAPI.cdn.resolveAssetUrl('images/room.webp')`. HTML and CSS URLs are still inlined.

```ts
rundotGameLibrariesPlugin({
  playable: { publicAssets: { rewriteScriptUrls: false } },
})
```

### Dynamic `import()` on Vite 6

Meta and Unity playables are one file. On Vite 6, the build stops when code that the ad reaches uses a dynamic `import()`. Use a static import, start the ad from a separate entry module that does not reach the dynamic import, or build with Vite 8.

### Check a prepared playable

Run `rundot marketing preview --name <name> --check` to check a campaign offline. Use `--playable <file> --network <network> --check` to check a standalone artifact. The CLI runs the bundled Cloud Run rules with Node when available. If Node is unavailable, the CLI reports the limit and checks the package format.

For Meta, use `window.FbPlayableAd.onCTAClick()` directly in the install handler. The static check can also confirm a variable initialized from the real browser `window` when no other code in that script writes to the variable. A preview uses a simulated bridge. Provider WebView behavior remains unverified.

### Per-network format & size matrix

Size caps use **decimal** bytes (`1 MB = 1,000,000 bytes`):

| Network | Artifact | Max size | Lifecycle / CTA runtime | Orientation |
|---|---|---|---|---|
| **Google Ads** | `playable.zip` (root `index.html`, max 512 files, ≤ 25 MB inflated) | `5,000,000` bytes (5 MB) | `ExitApi.exit()` (`exitapi.js` script tag + `ad.orientation` meta tag) | `responsive` (`portrait,landscape`), `portrait`, or `landscape` |
| **Meta** | Single-file `index.html` | `2,000,000` bytes (2 MB) | `FbPlayableAd.onCTAClick()` (MRAID forbidden) | `responsive`, `portrait`, or `landscape` |
| **Unity Ads** | Single-file `index.html` | `5,000,000` bytes (5 MB) | MRAID 3.0 (`mraid.js` tag, waits for `ready` + `viewableChange`, calls `mraid.open(storeUrl)`) | `responsive` (`both`), `portrait`, or `landscape` |

Set `PLAYABLE_ORIENTATION=portrait|landscape|responsive` when building, or configure `playable.orientation` in `rundotGameLibrariesPlugin`. If you invoke the plugin's `config` hook programmatically outside a Vite CLI/build call stack (or want to pin Vite 6 Rollup vs Vite 8 Rolldown output explicitly), pass `playable.viteVersion` (for example `'8.0.0'`).

### Offline SDK namespace behavior

Inside an ad-network playable, `system.getEnvironment()` reports `executionMode: 'playable'` with `capabilities.online: false`, `capabilities.persistence: 'ephemeral'`, `capabilities.cta: true`, and `capabilities.ads` / `capabilities.purchases` / `capabilities.subscriptions` / `capabilities.ctaGate` as `false`.

| Namespace | Behavior in ad-network playables |
|---|---|
| `playable` | `isPlayable()` returns `true`; `cta()` invokes the active network driver (`ExitApi.exit()`, `FbPlayableAd.onCTAClick()`, or `mraid.open(storeUrl)`); `complete()` records the outcome locally without rendering a host end card (your game must render its own end card and call `cta()` from its install button); `milestone()` is a synchronous no-op. |
| `system`, `lifecycles` | Local viewport/device/safe-area info, resize/orientation/visibility hooks, and MRAID viewable-state sleep/awake/pause/resume transitions. Playable `onPause`, `onResume`, `onAwake`, and `onSleep` dispatch logs synchronous listener errors and continues invoking remaining listeners. |
| `cdn` | Resolves relative bundled/inlined asset paths and `playable.cdnAssets` files without making remote CDN calls. A request for an unpacked CDN file returns no URL, logs one `[RUN:playable] unpacked CDN asset` line, and adds the path to `window.__RUNDOT_PLAYABLE__.missingCdnAssets`. |
| `appStorage` | In-memory ephemeral store for the ad session (cleared when the ad closes). |
| `liveops` | Reads inlined `rundot/liveops.config.json` defaults when present; never fetches over the network. |
| `ads`, `iap`, `shop`, `accessGate`, `navigation`, `credits`, `app`, `video`, `activity`, `analytics`, `logging`, `time`, `features`, `haptics`, `gamepad`, `preloader`, `multiplayer` | Sync-safe disabled or local no-op stubs matching their TypeScript interfaces (`CAPABILITY_DISABLED` / empty / no-op without MockOverlay or network calls). |
| `clips` | `isSupportedAsync()` resolves with `{ canRecord: false, canUseMicrophone: false, canUseCamera: false }`; `useGameAudio()` and `captureFrame()` are synchronous no-ops; recording and publish methods reject with `RundotApiError` (`code: 'PLAYABLE_OFFLINE'`). |
| Online-only async namespaces (`leaderboard`, `teamLeaderboard`, `social`, `ugc`, `ai`, `textGen`, `imageGen`, `audioGen`, `videoGen`, `files`, `simulation`, `entitlements`, `choices`, `stats`, `collectibles`, `avatar3d`, `notifications`, `popups`, `attribution`, `assetLibrary`, `spriteGen`, `threeDGen`) | Reject with `RundotApiError` (`code: 'PLAYABLE_OFFLINE'`); `videoGen.onJobStarted()` returns a no-op `{ unsubscribe() }` handle and `simulation.isEnabled()` returns `false`. |

### Eligibility checklist & audio

- **Single-player, offline-capable loop:** Games must boot and reach playable interaction with zero network requests. Build-time validation rejects external DOM/CSS URLs, unresolved relative references, static `Worker`/`SharedWorker` URLs that cannot be served (forbidden as relative files in single-file Meta/Unity HTML and required to exist in the archive — and be allowed by CSP `worker-src` — in Google ZIP builds), and explicit JS network calls (`fetch`, `WebSocket`, `EventSource`, `sendBeacon`, `XMLHttpRequest.open`) with literal external URLs, and warns on other external URL literals; test under a network-blocked preview to catch dynamic requests.
- **Audio muted until user gesture:** Ad networks require playables to start silent. Unlock Web Audio / HTML5 audio only inside a pointer/touch handler, check `RundotGameAPI.context?.initializeAsleep` (and subscribe to `lifecycles.onAwake`) for initially hidden MRAID ads, and suspend/resume audio on `lifecycles.onPause` and `lifecycles.onResume`.
- **Trigger CTA on completion or tap:** Call `RundotGameAPI.playable.cta({ action: 'install' })` from your install button or end-card handler so the network driver handles the store redirect.
