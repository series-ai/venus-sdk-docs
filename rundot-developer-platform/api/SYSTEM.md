# System API

The System API is the unified namespace for device, environment, and platform-capability data: anything that's about *the host the game is running in*, not about the game itself.

It also exposes platform actions that need a round trip to the host, like prompting the user to add the game to their home screen.

## Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Read-only platform info: synchronous, available after successful import initialization.
const device = RundotGameAPI.system.getDevice()
const env = RundotGameAPI.system.getEnvironment()
const isMobile = RundotGameAPI.system.isMobile()

// Add to Home Screen: async, requires a user gesture.
if (await RundotGameAPI.system.canAddToHomeScreen()) {
  showInGamePinPromptButton()
}
```

## Methods

### Device & environment (synchronous)

| Method | Returns | Use |
| --- | --- | --- |
| `getDevice()` | `DeviceInfo` | Screen/viewport size, orientation, pixel ratio, font scale, device type, haptics support. Does NOT include safe-area insets; use `getSafeArea()` for those. |
| `getEnvironment()` | `EnvironmentInfo` | Platform (`ios` / `android` / `web`), platform version, browser info, dev-mode flag. |
| `getSafeArea()` | `SafeArea` | Padding inside the game viewport. See the [Safe Area guide](SAFE_AREA.md) for edges the host already clears. |
| `isMobile()` | `boolean` | `true` on iOS, Android, or any mobile browser. |
| `isWeb()` | `boolean` | `true` on the web platform or desktop browser. |
| `isSteamDesktop()` | `boolean` | `true` when running on the Steam channel on a desktop/laptop PC (Steam client, NOT Steam Deck hardware). Mutually exclusive with `isSteamDeck()`. |
| `isSteamDeck()` | `boolean` | `true` when running on Steam Deck hardware. Mutually exclusive with `isSteamDesktop()`. |

For the full `DeviceInfo`, `EnvironmentInfo`, and `SafeArea` field shapes, see the [Environment API](ENVIRONMENT.md) and [Safe Area](SAFE_AREA.md) pages.

These methods read cached host data.
The SDK starts initializing automatically on module import.
When built with `rundotGameLibrariesPlugin()`, HTML entry modules are gated automatically until initialization settles.
Games built without that Vite plugin (or scripts loaded outside an HTML entry) must `await RundotGameAPI.initializeAsync()` before reading cached host data.
An arbitrary first await is not an initialization guarantee.
The SDK catches initialization errors internally.
Module import can resolve even when initialization fails.
If initialization fails, host cache getters still throw errors.

{% hint style="warning" %}
If initialization fails or host data is missing, getters throw runtime errors:
- `getDevice()` throws: `'[RUN] Device not available. SDK initialization has not completed. Check the SDK initialization error in the console before calling getDevice().'`
- `getEnvironment()` throws: `'[RUN] Environment not available. SDK initialization has not completed. Check the SDK initialization error in the console before calling getEnvironment().'`
- `getSafeArea()` throws: `'[RUN] Safe area not available. SDK initialization has not completed. Check the SDK initialization error in the console before calling getSafeArea().'`
{% endhint %}

### `isMobile()` / `isWeb()` are not strict complements

These resolve from `getEnvironment()`:

- `isMobile()` returns `true` for `platform` `'ios'` or `'android'`; on web it returns `browserInfo.isMobile`. If neither the platform nor `browserInfo` resolves, it defaults to `true` (a conservative "assume mobile" fallback).
- `isWeb()` returns `true` when `platform === 'web'`, or when `browserInfo` is present and `browserInfo.isMobile` is `false` (desktop web). Otherwise `false`.

Because of the default-`true` fallback, an unknown platform with no `browserInfo` is `isMobile()` true and `isWeb()` false; a desktop browser is `isWeb()` true and `isMobile()` false. Don't assume one is the negation of the other.

### Steam platform detection (`isSteamDesktop()` and `isSteamDeck()`)

Steam channel detection distinguishes between desktop clients and handheld Steam Deck hardware:

- `isSteamDesktop()` returns `true` on the Steam client running on desktop/laptop PCs (Windows, macOS, Linux desktop).
- `isSteamDeck()` returns `true` on Steam Deck hardware running SteamOS.
- **Mutual Exclusivity**: `isSteamDesktop()` and `isSteamDeck()` are mutually exclusive; both are `false` outside of the Steam channel.
- To detect if the game is running on Steam regardless of hardware, check:
  ```typescript
  const isSteam = RundotGameAPI.system.isSteamDesktop() || RundotGameAPI.system.isSteamDeck()
  ```
- Use `isSteamDeck()` to branch UX specifically for the handheld format: enabling gamepad-first focus navigation, scaling up HUD/font touch targets, or default controller glyphs.

### Deprecated top-level aliases

`RundotGameAPI.isMobile()` and `RundotGameAPI.isWeb()` still exist as top-level aliases that redirect to the `system.` versions and log a deprecation warning. Use `RundotGameAPI.system.isMobile()` / `RundotGameAPI.system.isWeb()` instead.

### Add to Home Screen (asynchronous)

| Method | Returns | Use |
| --- | --- | --- |
| `canAddToHomeScreen()` | `Promise<boolean>` | Whether the host can present an install prompt for this game right now. |
| `addToHomeScreen()` | `Promise<AddToHomeScreenResult>` | Show the host confirmation modal and, on confirm, trigger the platform install prompt. Resolves `{ added: boolean }`. |

#### `canAddToHomeScreen()`

Resolves to `false` when:

- The host has not surfaced a deferred install prompt: either the browser hasn't decided the site is installable yet, or the user has already installed it.
- The platform is iOS Safari (no programmatic install API exists; users must use the Safari Share menu manually).
- The running game has no thumbnail.
- A per-session cooldown is active because the user already dismissed the prompt for this game during this app session.

Use this before showing your own "pin this game" CTA so the CTA isn't displayed when it would no-op.

```typescript
const canPin = await RundotGameAPI.system.canAddToHomeScreen()
setPinButtonVisible(canPin)
```

#### `addToHomeScreen()`

Shows the host's "Add to Home Screen" confirmation modal. On confirm, the host triggers the platform install prompt (PWA install on supported browsers). On cancel (either the modal or the system prompt) resolves `{ added: false }`.

Returns the named type `AddToHomeScreenResult` (`{ added: boolean }`). `added: true` normally means the user accepted and the icon was pinned. On platforms that don't surface acceptance back to the SDK, `added: true` means the prompt flow launched successfully, which isn't a strict confirmation that the icon was pinned. Treat it as "the flow ran", not "the install definitely completed".

This call has no timeout: the host modal and the platform install dialog wait for the user, so the returned promise can stay pending for an arbitrary amount of time. Don't race it against your own timeout.

```typescript
async function onPlayerTappedPinButton() {
  const result = await RundotGameAPI.system.addToHomeScreen()
  if (result.added) {
    analytics.track('pinned_to_homescreen')
  }
}
```

##### Browser user-gesture requirement

Most browsers only honor an install prompt inside a user-initiated event handler. Call `addToHomeScreen()` in direct response to a user tap (button click), **not** from a timer, async callback, network response, or cutscene step. If called outside a user gesture the call resolves `{ added: false }` without showing UI.

```typescript
//  GOOD: direct response to a tap
button.addEventListener('click', async () => {
  await RundotGameAPI.system.addToHomeScreen()
})

//  BAD: fires after a delay, browser will reject the prompt
setTimeout(() => RundotGameAPI.system.addToHomeScreen(), 5000)
```

##### iOS

iOS Safari does not expose a programmatic install API. On iOS, `canAddToHomeScreen()` returns `false` and `addToHomeScreen()` resolves `{ added: false }` without showing UI. If you want iOS users to pin the game, surface your own instructional UI pointing to the Safari Share menu.

##### Per-session cooldown

If the user dismisses the modal once for a game, that game is silenced for the remainder of the app session: `canAddToHomeScreen()` returns `false`, and `addToHomeScreen()` resolves `{ added: false }`. This applies equally to SDK-triggered and host-toolbar-triggered prompts.

### Fullscreen and pointer input (asynchronous)

Fullscreen is enabled by default. Set `"fullscreenEnabled": false` in the game
config when the game must opt out. Deploy a new version after you change the
setting.

The RUN.world host toolbar shows its fullscreen control only on desktop web and
Steam desktop. Steam Deck is already fullscreen and has no toggle. Native mobile
and mobile web do not show the host toolbar control. On mobile web, fullscreen
works only through your game's own control calling `requestFullscreen()`.

| Method | Returns | Use |
| --- | --- | --- |
| `canFullscreen()` | `boolean` | Synchronous helper returning true when `capabilities.fullscreen === 'toggleable'`. |
| `requestFullscreen(options?)` | `Promise<FullscreenState>` | Ask the host to enter fullscreen. Set `pointerLock: true` for relative pointer input. |
| `exitFullscreen()` | `Promise<FullscreenState>` | Ask the host to exit fullscreen and release the cursor. |
| `setPointerLock(locked)` | `Promise<PointerLockResult>` | Free or capture the cursor WITHOUT leaving fullscreen. |
| `getFullscreenState()` | `Promise<FullscreenState>` | Read `{ active, pointerLocked }` from the host. |
| `onFullscreenStateChange(listener)` | `() => void` | Listen for browser, Steam, toolbar, and Escape changes. |
| `onPointerInput(listener)` | `() => void` | Receive move, button, and wheel input during host pointer lock. |

#### Check the capability first, synchronously

Use `canFullscreen()` to check if the player can toggle fullscreen:

```typescript
if (RundotGameAPI.system.canFullscreen()) {
  // Show fullscreen toggle button
}
```

Or inspect `capabilities.fullscreen` directly on the environment:

```typescript
const { capabilities } = RundotGameAPI.system.getEnvironment()

capabilities.fullscreen  // 'unavailable' | 'always-on' | 'toggleable'
capabilities.pointerLock // boolean
```

`'always-on'` means the surface is permanently fullscreen and the player cannot
leave it — Steam Deck and TV apps. Show no enter/exit control there, but the
game IS fullscreen, so lay out for it. `'unavailable'` means no host fullscreen
at all. Only `'toggleable'` should draw a fullscreen button.

> [!NOTE]
> RUN Studio's game preview hosts fullscreen and pointer lock the same way the published game page does, so on a desktop browser you can test both there. In local development (`MockHost`, and `PlaygroundHost` outside Studio), `capabilities.fullscreen` is `'unavailable'` because there is no host window to take over, and `canFullscreen()` returns `false`.

`capabilities.pointerLock` reports availability, not success. An individual
capture can still be refused by the engine, the player, or focus loss. Always
branch on the result of the call.

Call `requestFullscreen()` and `setPointerLock(true)` from a direct player
action. The call must be the first awaited operation in that handler. A network
call or another awaited operation can consume the browser user action.

#### The three states

A game has three states, not two:

| `active` | `pointerLocked` | What it is |
| --- | --- | --- |
| `false` | `false` | Windowed. |
| `true` | `false` | Fullscreen with a visible cursor — a pause menu, inventory, or shop. |
| `true` | `true` | Fullscreen with a captured cursor — mouse-look play. |

`setPointerLock()` moves between the last two without leaving fullscreen.
`exitFullscreen()` leaves fullscreen entirely. Use the right one: calling
`exitFullscreen()` to open a menu drops the player out of fullscreen as well.

```typescript
function openPauseMenu(): void {
  // No gesture needed to release.
  void RundotGameAPI.system.setPointerLock(false)
  showMenu()
}

resumeButton.addEventListener('click', async () => {
  const result = await RundotGameAPI.system.setPointerLock(true)
  if (!result.pointerLocked) {
    // `reason` is 'refused' | 'timeout' | 'unsupported' | 'not-fullscreen' |
    // 'not-owner'. A refusal is normal — keep the menu open and let the player
    // click again.
    showResumePrompt(result.reason)
    return
  }
  hideMenu()
})
```

After the PLAYER releases the cursor with Escape, the engine requires a fresh
click before it will capture again. After your own `setPointerLock(false)`, some
engines allow recapture with no gesture and others do not. Always drive
recapture from a click, and always check the result.

```typescript
if (RundotGameAPI.system.getEnvironment().capabilities.fullscreen === 'toggleable') {
  const stopInput = RundotGameAPI.system.onPointerInput((input) => {
    if (input.type === 'move') {
      camera.rotate(input.movementX, input.movementY)
    } else if (input.type === 'button' && input.pressed && input.button === 0) {
      fire()
    } else if (input.type === 'wheel') {
      selectWeapon(input.deltaY)
    }
  })
  const stopState = RundotGameAPI.system.onFullscreenStateChange((state) => {
    // Free cursor while fullscreen is the menu state, not a quit.
    if (!state.active) return exitToWindowedLayout()
    setPaused(!state.pointerLocked)
  })

  startButton.addEventListener('click', async () => {
    // This must be the first awaited operation in this handler.
    const state = await RundotGameAPI.system.requestFullscreen({
      pointerLock: true,
    })
    if (!state.pointerLocked) return
  })

  registerGameCleanup(() => {
    stopInput()
    stopState()
  })
}
```

Pointer values are raw browser values. The SDK does not adjust them for device
pixel ratio or pointer acceleration. Move events are combined once per animation
frame. Button and wheel events are sent at once.

#### Escape

Escape frees the cursor before it quits. While the cursor is captured, the first
Escape releases it and KEEPS the game fullscreen — that is the moment to open
your pause menu. A second Escape leaves fullscreen.

The RUN.world toolbar stays visible throughout and shows `Hit Esc to show cursor`
while the cursor is captured. The browser says how to leave fullscreen; in the
Steam desktop app the toolbar shows `Press Esc to exit full screen`.

Some engines release the cursor and leave fullscreen on a single Escape, and most
do not deliver that keydown to the page at all. Never count the presses. Use
`onFullscreenStateChange()` as the source of truth and handle a jump straight to
`{ active: false, pointerLocked: false }`.

Direct `Element.requestFullscreen()` and `Element.requestPointerLock()` calls are
not supported. RUN.world does not grant these permissions to the game iframe.
Use the System API. An old host can lack these methods. The SDK then returns safe
unsupported values after its request timeout.

#### Platform support

| Platform | Fullscreen | Pointer lock |
| --- | --- | --- |
| Current Chromium and Firefox desktop browsers | Host document fullscreen | Supported when the unprefixed Pointer Lock API is available |
| Desktop Safari 16.4 or later | Host document fullscreen | Supported when the unprefixed Pointer Lock API is available |
| Mobile web (Android, iPad) | Host document fullscreen through the SDK only; no toolbar control | Combined mode works only when Pointer Lock is available |
| iPhone Safari | `unavailable` (no page Fullscreen API) | Not supported |
| iOS and Android native apps | `unavailable` | Not supported |
| Steam desktop | Native WINDOW fullscreen, not document fullscreen | Relative pointer input uses host document pointer lock |
| Steam Deck | `always-on`. No toolbar toggle, and `exitFullscreen()` only frees the cursor. | Supported — the trackpads report as a mouse |
| Fire TV and other TV surfaces | `always-on` | Not supported |

## Patterns

- **Pin at the magic moment.** Call `canAddToHomeScreen()` before showing a "Keep this game on your phone?" CTA after a high-engagement beat (boss defeat, quest completion). Trigger `addToHomeScreen()` from the CTA tap.
- **Don't autofire.** A prompt the user didn't ask for trains them to dismiss it. Always require a user tap.
- **Respect the cooldown.** Don't poll `canAddToHomeScreen()` repeatedly to retry; once it returns `false` for a session, accept it.
- **Use state events.** Browser, Steam, and toolbar controls can change fullscreen without an SDK request.
- **Read the capability, don't infer it.** `capabilities.fullscreen === 'always-on'` is the Steam Deck and TV case; drawing an enter/exit button there gives the player a control that cannot do anything.
- **Menu means `setPointerLock(false)`, not `exitFullscreen()`.** Only quit fullscreen when the player asks to quit fullscreen.
- **Clean up listeners.** Call both unsubscribe functions when the game stops.

## Best Practices

- Treat `canAddToHomeScreen()` as the source of truth for whether to render your CTA. Don't try to recreate the host's logic by checking platform manually.
- Don't gate `addToHomeScreen()` on `isMobile()` alone: `canAddToHomeScreen()` already encodes everything you need.
- Show the player something tangible *before* prompting (level cleared, loot earned). Pinning is friction; pay for it with an emotional payoff.
