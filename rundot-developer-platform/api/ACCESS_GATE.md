# Access Gate API

Control access to premium APIs based on user authentication status.

---

## Overview

The Access Gate sits in front of sensitive SDK methods (TextGen, ImageGen, AudioGen, SpriteGen, ThreeDGen, UGC account mutations, and multiplayer) and blocks anonymous users from calling them. When a gated method is invoked:

1. The gate checks whether the current user is authenticated.
2. If **auto-prompt login** is enabled, the SDK automatically shows a login prompt.
3. If the user logs in successfully the original call proceeds. Otherwise the returned Promise rejects with an `AccessDeniedError`.

This lets you build features that gracefully degrade for anonymous users while keeping premium functionality behind authentication.

{% hint style="info" %}
Gated methods are always async and never throw synchronously, even when auto-prompt is disabled. The gate returns a rejected Promise, so always `await` the call (or attach `.catch()`); a non-awaited gated call produces an unhandled rejection rather than a synchronous throw.
{% endhint %}

## Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'
import { AccessDeniedError } from '@series-inc/rundot-game-sdk'

// Auto-prompt is ON by default: anonymous users see the login prompt
// automatically when calling a gated method.
try {
  const result = await RundotGameAPI.imageGen.generate({
    prompt: 'A cute pixel art cat',
  })
} catch (error) {
  if (error instanceof AccessDeniedError) {
    // User cancelled or dismissed the login prompt
    console.log('Login required to generate images')
  }
}
```

---

## Gated Namespaces & Methods

The following SDK methods are protected by the Access Gate and require an authenticated user. These tables match the records in `packages/sdk/src/access-gate/gatedCalls.ts`, which the gate and `requiresSignIn` both read.

### TextGen

| Method | Description |
|--------|-------------|
| `textGen.requestChatCompletionAsync(params)` | Chat completion |
| `textGen.requestChatCompletionStreamAsync(params)` | Streaming chat completion |
| `textGen.requestPromptCompletionAsync(params)` | Prompt completion |
| `textGen.requestPromptCompletionStreamAsync(params)` | Streaming prompt completion |
| `textGen.getAvailableCompletionModels()` | List the completion models |
| `textGen.decide(params)` | Pick one option with the model |

### ImageGen

| Method | Description |
|--------|-------------|
| `imageGen.generate(params)` | Generate an image from a prompt |
| `imageGen.estimateDepth(params)` | Estimate a depth map for an image |
| `imageGen.removeBackground(params)` | Remove the background from an image |
| `imageGen.upscaleImage(params)` | Upscale an image |

`imageGen.listModels()` and `imageGen.getCompletedJobs()` are **ungated**. They spend nothing and take no caller input.

### AudioGen

| Method | Description |
|--------|-------------|
| `audioGen.generate(params)` | Generate audio from a prompt |
| `audioGen.designVoices(params)` | Design candidate voices |
| `audioGen.saveDesignedVoice(params)` | Save a designed voice for reuse |

### SpriteGen

| Method | Description |
|--------|-------------|
| `spriteGen.generate(params)` | Generate a sprite |
| `spriteGen.animate(params)` | Animate a sprite |

### ThreeDGen

| Method | Description |
|--------|-------------|
| `threeDGen.generate(params)` | Generate a 3D model |
| `threeDGen.remesh(params)` | Remesh an existing model |
| `threeDGen.rig(params)` | Rig a model for animation |
| `threeDGen.animate(params)` | Animate a rigged model |

### UGC account mutations

Browse, get, and `recordUse` remain **ungated**. `recordUse` accepts anonymous users so plays can be counted without prompting them to log in. Account mutations require authentication.

| Method | Description |
|--------|-------------|
| `ugc.create(params)` | Publish new content |
| `ugc.update(params)` | Update existing content |
| `ugc.delete(id)` | Delete content |
| `ugc.like(id)` | Like content |
| `ugc.unlike(id)` | Unlike content |
| `ugc.report(params)` | Report content (`UgcReportParams`) |

### Multiplayer

Every realtime multiplayer entry point except `joinRoomByCode` requires `authenticated_18plus` by default. `send`
and `leave` live on the `ServerRoom` returned by an entry point, so they
follow the same rule as the call that opened the room.

**`joinRoomByCode(code)` is open to guests in every game.** A room code is an invite from someone already in the room, so a guest who has one joins without signing in. A common flow: a signed-in host creates the room and shares its code, and friends join as guests. Guests get a `Guest-NNNN` name and no platform room chat.

When a game opts into guest multiplayer (`allowAnonymous` / `guestMultiplayerEnabled`), the other room entry points and the staged-lobby calls admit anonymous players too. These are the calls that follow the per-game guest opt-in: `createRoom`, `joinOrCreateRoom`, `joinRoomById`, `matchmakeRoom`, `listPublicRooms`, `createStagedLobby`, `commitStagedLobby`, `transferStagedLobby`, `cancelStagedLobby`, and `joinRoomWithAirlockTicket`. Without the opt-in, they need a signed-in player.

**`getUserRooms(options?)` and `invitePlayers(...)` always need a signed-in account**, even when guest multiplayer is enabled. Room history, member lists, and invitations are tied to a durable account rather than an ephemeral guest identity. Check `!RundotGameAPI.accessGate.isAnonymous()` before calling `getUserRooms()` in games that support guest play.

| Method | Description |
|--------|-------------|
| `multiplayer.createRoom(roomType)` | Create a realtime room. Not for a `queue: 'group'` room type (see below). Follows the guest opt-in. |
| `multiplayer.joinOrCreateRoom(roomType)` | Join an open room, or create one. Not for a `queue: 'group'` room type (see below). Follows the guest opt-in. |
| `multiplayer.joinRoomByCode(code)` | Join a room by its share code. Open to guests in every game. |
| `multiplayer.joinRoomById(roomId)` | Join a room by its id. Follows the guest opt-in. |
| `multiplayer.matchmakeRoom(roomType)` | Pair into a room via matchmaking. Use this for a `queue: 'group'` room type. Follows the guest opt-in. |
| `multiplayer.listPublicRooms(...)` | List public rooms. Follows the guest opt-in. |
| `multiplayer.createStagedLobby(req)` | Open a staged lobby for squad admission. Follows the guest opt-in. |
| `multiplayer.commitStagedLobby(req)` | Commit a member to a staged lobby. Follows the guest opt-in. |
| `multiplayer.transferStagedLobby(req)` | Move a member into another staged lobby. Follows the guest opt-in. |
| `multiplayer.cancelStagedLobby(req)` | Leave or cancel a staged lobby. Follows the guest opt-in. |
| `multiplayer.joinRoomWithAirlockTicket(ticket)` | Join the room a staged lobby admitted the squad to. Follows the guest opt-in. |
| `multiplayer.getUserRooms(options?)` | List the caller's rooms. Always needs a signed-in account. |
| `multiplayer.invitePlayers(...)` | Invite players to a room. Always needs a signed-in account. |

`createRoom()` and `joinOrCreateRoom()` throw `GROUP_QUEUE_REQUIRED` on a room type with `fillPolicy.queue: 'group'`. Call `matchmakeRoom()` for that room type instead. See [Group queue rooms](MULTIPLAYER.md#group-queue-rooms).

### Check before you call: `requiresSignIn`

A game can ask whether a call needs sign-in before it makes the call. It can then take another path for a guest and open no login prompt:

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// A guest in a game without the opt-in cannot create a squad lobby.
// Show a "sign in to play with friends" button instead of calling it.
if (RundotGameAPI.accessGate.requiresSignIn('multiplayer.createStagedLobby')) {
  showSignInForSquads()
} else {
  await RundotGameAPI.realtime.createStagedLobby({ roomType: 'squad', expectedSeats: 4 })
}
```

`requiresSignIn(call)` returns:

- `true` when the player is anonymous and the call is gated for them.
- `false` when the player is signed in, or when the call is not gated.
- For `multiplayer.joinRoomByCode`, `false` in every game, on a RUN app that sends the game's guest rules.
- For a call that follows the guest opt-in, `false` when the game allows guests, on the same apps.
- For any multiplayer call, `true` for a guest on an older RUN app that does not send the game's guest rules, since the SDK cannot know them there. The call itself may still succeed there.

RUN sends the game's guest rules to the SDK when the game starts, and the gate and `requiresSignIn` both read them, so the answer matches what the call would do. If RUN refuses a guest's multiplayer call anyway, for example because the game's setting changed while it was open, the SDK shows the login prompt and, once the player signs in, makes the call again.

A gated call with auto prompt on waits until the player closes or completes the login prompt. If the player did not sign in, the call rejects with `AccessDeniedError`. A multiplayer call cancelled through its `signal` while the prompt is open rejects with the abort reason and is not retried. Use `requiresSignIn` to avoid that prompt altogether.

`requiresSignIn` does not check age. `getAccessTier()` returns only `'anonymous'` or `'authenticated_18plus'`, so a signed-in player is never reported as needing sign-in here.

---

## Error Handling

Gated methods throw `AccessDeniedError` when the user does not meet the required access tier. Catch it to show custom UI or fall back gracefully:

```typescript
import { AccessDeniedError } from '@series-inc/rundot-game-sdk'

try {
  await RundotGameAPI.imageGen.generate({ prompt: 'A sunset' })
} catch (error) {
  if (error instanceof AccessDeniedError) {
    console.log(error.requiredTier) // 'authenticated_18plus'
    console.log(error.action)       // always 'prompt_login' for SDK-gated calls
  }
}
```

### AccessDeniedError

| Property | Type | Description |
|----------|------|-------------|
| `requiredTier` | `AccessTier` | The tier the user must reach (`'anonymous'` | `'authenticated_18plus'`) |
| `action` | `'prompt_login' | 'prompt_age_gate'` | The remediation action required to satisfy the gate. SDK-gated method calls always set this to `'prompt_login'`; `'prompt_age_gate'` exists on the type for host-side age-gated flows and is never emitted by a gated SDK call. |

---

## API Reference

### `RundotGameAPI.accessGate`

| Method / Property | Returns | Description |
|-------------------|---------|-------------|
| `getAccessTier()` | `AccessTier` | Current user's access tier (`'anonymous'` or `'authenticated_18plus'`) |
| `isAnonymous()` | `boolean` | `true` if the user is not logged in |
| `promptLogin(options?)` | `Promise<PromptLoginResult>` | Show the login dialog and return the result. Pass `{ feature }` to tell the player which feature needs an account; gated SDK calls set it for you. |
| `autoPromptLogin` | `boolean` | Get or set whether gated calls auto-prompt login for anonymous users |
| `requiresSignIn(call)` | `boolean` | `true` if `call` (for example `'imageGen.generate'`) needs a signed-in player and the player is anonymous. Makes no prompt. See [Check before you call](#check-before-you-call-requiressignin). |

{% hint style="info" %}
`getAccessTier()` and `isAnonymous()` are resolved entirely client-side from the cached profile; they do no network round-trip and reflect the last known auth state. The tier is `'anonymous'` when there is no cached profile or the profile is anonymous, otherwise `'authenticated_18plus'`. `isAnonymous()` is exactly `getAccessTier() === 'anonymous'`.
{% endhint %}

### Types

```typescript
type AccessTier = 'anonymous' | 'authenticated_18plus'

// Shown on the login dialog as the reason sign-in is needed
type AccessGateFeature = 'multiplayer' | 'ai-chat' | 'ai-generation' | 'user-content'

interface PromptLoginOptions {
  feature?: AccessGateFeature
}

interface PromptLoginResult {
  success: boolean
  profile?: Profile
}

interface Profile {
  id: string
  username: string
  name?: string
  avatarUrl?: string | null
  isAnonymous?: boolean
}

// A gated call, as `requiresSignIn` takes it: '<surface>.<method>'.
// Surfaces: textGen, imageGen, audioGen, spriteGen, threeDGen, ugc, multiplayer.
// Examples: 'imageGen.generate', 'multiplayer.createStagedLobby'.
// The SDK exports the exact union as `GatedCall`. Only the gated names in it
// are valid. A name that is not gated is a type error.
```

---

## Best Practices

- **Leave auto-prompt enabled** unless you need full control over when the login dialog appears. It provides the smoothest experience for anonymous users who trigger a gated feature.
- **Catch `AccessDeniedError`** at the call site so you can show contextual feedback (e.g. "Log in to generate images") rather than a generic error.
- **Check `isAnonymous()` up front** if you want to hide or disable UI for features that require login, rather than waiting for the call to fail.
- **Don't gate-check manually** before calling gated methods, the SDK handles it for you. Calling `isAnonymous()` is useful for UI hints, but the gate itself is automatic.
