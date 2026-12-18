# Navigation API (BETA)

Open RUN pages, navigate between games, and manage the app navigation stack.

{% hint style="warning" %}
All SDK methods can reject, and unhandled rejections crash the app. Always wrap SDK calls in `try/catch` or attach a `.catch()` handler. See [Error Handling](../error-handling.md) for details.
{% endhint %}

---

## Open a RUN page

### `navigateToRunPage(destination)`

Open an allowed RUN page inside the host app on web, iOS, Android, and the desktop client. The host keeps the current login session; it does not load the page inside your game iframe. The one exception is the `remix` destination on iOS and Android, which opens in the system browser because Studio is web-only.

| Destination | Fields | Opens |
|-------------|--------|-------|
| `{ page: 'jam', slug, gameId? }` | Jam slug; optional game/content ID to highlight | The Vote button in the game's in-game toolbar when it is showing for that jam; otherwise the jam leaderboard |
| `{ page: 'jams' }` | None | Jams hub |
| `{ page: 'profile', username }` | Creator's username, without `@` | Creator profile |
| `{ page: 'catalog' }` | None | Game catalog |
| `{ page: 'remix', link }` | A full Studio remix link, as copied from **Share remix link** in Studio | The remix landing page for that project |

### "Vote for me" buttons

Players vote from the **Vote** button in the game's toolbar while a jam is voting. The button appears in every in-game toolbar layout, including the landscape side rails on sideways phones and native-app tablets. When your game asks for its own jam, RUN keeps the game open and pulses that Vote button so the player can tap it, rather than taking them to another page. The game does not close, and the call resolves once the button pulses.

RUN pulses the button when all of these are true:

- the jam is voting and your game is an entry, so the Vote button is in the current toolbar layout;
- `slug` is that jam;
- `gameId` is left out or is your own game's ID;
- the host is not always fullscreen, as Steam Deck is.

Otherwise RUN opens the jam leaderboard (highlighting `gameId` if you passed one) and closes the game, as described below. That covers games outside voting, entries other than your own, and always-fullscreen hosts, where the toolbar stays hidden. On other hosts, if the game is fullscreen, RUN leaves fullscreen first so the toolbar shows.

For example, wire a "Vote for me" button to your jam entry:

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

document.querySelector('#vote-for-me')?.addEventListener('click', async () => {
  try {
    await RundotGameAPI.navigateToRunPage({
      page: 'jam',
      slug: 'your-jam-slug',
      gameId: 'your-game-id',
    })
  } catch (error) {
    console.error('Could not open jam voting', error)
  }
})
```

- **Save progress before calling.** Unless the request pulsed the Vote button, navigation closes the game through the host's normal leave-game flow and clears game-to-game return context. Back does not automatically restore the game or unsaved state; players can relaunch it normally. Write the button to work either way: save first, and do not rely on code after the call running.
- The optional `gameId` maps to the jam page's `?game=` highlight. Omit it to open the general board. Neither the pulse nor the page casts a vote; the player taps Vote, and voting prompts sign-in when required.
- The host releases fullscreen and pointer lock before navigating. Steam Deck stays fullscreen but releases the cursor. If release fails, the request rejects without navigating.
- Destinations are typed objects, not URLs or arbitrary routes. The host rejects unknown fields, path traversal, and reserved profile route names. Jam slugs use lowercase letters/numbers separated by single hyphens (maximum 200 characters); usernames use letters, numbers, hyphens, and underscores (maximum 38). An optional `gameId` must be a non-empty string of at most 512 characters without surrounding whitespace or control characters.
### "Remix this game" buttons

Pass a Studio remix link to send players to a project's remix landing page, where they can copy the project into their own Studio workspace. Copy the link in Studio from **Share remix link** on the source project and paste it in full; do not extract the token yourself. The link does not have to be for your own game — any valid remix link works, so you can link to a starter kit or a collaborator's project.

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

document.querySelector('#remix-me')?.addEventListener('click', async () => {
  try {
    await RundotGameAPI.navigateToRunPage({
      page: 'remix',
      link: 'https://w.run/remix/paste-your-remix-link-token-here',
    })
  } catch (error) {
    console.error('Could not open the remix page', error)
  }
})
```

- The host validates the link's shape only: an `https` RUN link with the path `/remix/<token>`. It does not check that the link still exists before navigating, so if remixing was turned off after you shipped, the landing page tells the player the project is not remixable. Test your link before you publish.
- On web, the link must belong to the environment that serves the game, so a staging remix link in a production game rejects and the game stays open. Ship the production link in published games. On iOS and Android the browser opens the link in its own environment, so no such check runs there.
- Studio runs on the web, so on iOS and Android this destination opens the remix page in the player's system browser instead of in-app. The game still closes through the normal leave-game flow, so save progress first, as with the other destinations.
- If no browser on a native device can open the link, the call rejects and the game stays open.

- Call from a player action. No popup permission or browser gesture forwarding is needed because the host routes internally; the iframe sandbox is unchanged.
- Mock and playground mode log the destination without leaving the game. Older hosts and shells without RUN-page routing can reject or time out; handle the error rather than falling back to `window.open` or top-frame navigation. Both the game SDK and host need this API available.

---

## Game-to-Game Navigation

Launch another game from within your game, optionally passing data forward and preserving context for when the player returns.

**Key Features:**
- Navigate the player to a different game by ID
- Pass arbitrary data to the target game on launch
- Receive data back when the player returns from the target game
- Single-depth: only one level of return context is preserved

### Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Navigate to another game
await RundotGameAPI.navigateToGame('target-game-id', {
  launchContext: { level: 5, score: 1000 },
  returnContext: { checkpoint: 'boss-fight' },
})
```

### How It Works

```
Game A calls navigateToGame('game-b', { launchContext, returnContext })
     |
     v
Game A is unmounted
     |
     v
Game B initializes -- context.g2gLaunch contains launchContext
     |
     v
User taps "back" in host UI
     |
     v
Game B is unmounted
     |
     v
Game A initializes -- context.g2gReturn contains returnContext
```

1. **Navigate**: Game A calls `navigateToGame` with the target game ID and optional context data. The current game is unmounted immediately.
2. **Target receives launch data**: When Game B initializes, `context.g2gLaunch` contains whatever `launchContext` Game A provided.
3. **Return**: When the player navigates back (via the host's back button), Game A re-initializes and `context.g2gReturn` contains the `returnContext` that Game A originally provided.

### Complete Example

**Game A, the source game:**

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Check if we're returning from a G2G navigation
const context = RundotGameAPI.context
if (context.g2gReturn) {
  console.log('Returned from another game:', context.g2gReturn)
  restoreCheckpoint(context.g2gReturn.checkpoint)
}

// Navigate to Game B
async function visitGameB() {
  await RundotGameAPI.navigateToGame('game-b-id', {
    launchContext: { referrer: 'game-a', giftItem: 'sword-of-fire' },
    returnContext: { checkpoint: 'level-3-hub' },
  })
  // This code never runs; the game is unmounted after navigateToGame
}
```

**Game B, the target game:**

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const context = RundotGameAPI.context
if (context.g2gLaunch) {
  console.log('Launched from:', context.g2gLaunch.referrer)
  grantItem(context.g2gLaunch.giftItem)
}
```

### `navigateToGame(targetGameId, options?)`

Navigate the player to another game. The current game is unmounted.

```typescript
await RundotGameAPI.navigateToGame(targetGameId, options)
```

#### Parameters

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `targetGameId` | `string` | Yes | The ID of the game to navigate to |
| `options.launchContext` | `Record<string, any>` | No | Data passed to the target game, available as `context.g2gLaunch` |
| `options.returnContext` | `Record<string, any>` | No | Data restored when returning to this game, available as `context.g2gReturn` |

### Reading G2G Context

After initialization, check `RundotGameAPI.context` for G2G data:

| Field | Type | Present when |
|-------|------|--------------|
| `context.g2gLaunch` | `Record<string, any>` | This game was launched via `navigateToGame` from another game |
| `context.g2gReturn` | `Record<string, any>` | The player returned from a game that this game navigated to |

Both fields are `undefined` when the game is launched normally (not via G2G navigation).

### Design Constraints

- **Single-depth only.** If Game A navigates to Game B, and Game B navigates to Game C, only the B-to-C return context is preserved. Game A's return context is overwritten.
- **Session-scoped.** G2G state is held in memory only and is not persisted across app restarts.
- **Current game is unmounted.** After calling `navigateToGame`, your game is destroyed. Any unsaved state will be lost, so save before navigating.

---

## Stack Navigation

Push and pop games onto a navigation stack managed by the host.

### `pushAppAsync(appId, options?)`

Push a new game onto the navigation stack.

```typescript
await RundotGameAPI.pushAppAsync('other-game-id', {
  contextData: { from: 'main-menu' },
  appParams: { mode: 'challenge' },
})
```

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `appId` | `string` | Yes | The game to push onto the stack |
| `options.contextData` | `any` | No | Context data for the target game |
| `options.appParams` | `any` | No | App-specific parameters |

### `popAppAsync()`

Pop the current game off the navigation stack, returning to the game below.

```typescript
await RundotGameAPI.popAppAsync()
```

### `getStackInfo()`

Get information about the current navigation stack.

```typescript
const info = RundotGameAPI.getStackInfo()
console.log(info.isInStack, info.stackPosition)
```

**Returns:** `NavigationStackInfo`

```typescript
interface NavigationStackInfo {
  isInStack: boolean
  stackPosition: number
  isTopOfStack: boolean
  stackDepth: number
  parentInstanceId: string
}
```

| Field | Type | Description |
|-------|------|-------------|
| `isInStack` | `boolean` | Whether the game is part of a navigation stack |
| `stackPosition` | `number` | Current position in the stack (0-indexed) |
| `isTopOfStack` | `boolean` | `true` when this game is the topmost (most recently pushed) entry in the stack |
| `stackDepth` | `number` | Total number of entries currently on the stack; compare against `stackPosition` to know where you sit |
| `parentInstanceId` | `string` | Instance ID of the game directly below this one (the game that pushed it); `null` when not in a stack |

{% hint style="info" %}
The public `RundotGameAPI` type currently declares only `isInStack` and `stackPosition`. The host returns all five fields at runtime, so to read `isTopOfStack`, `stackDepth`, or `parentInstanceId` in TypeScript you may need to cast the result to `NavigationStackInfo`.
{% endhint %}

### `requestPopOrQuit(options?)`

Request to pop from the stack or quit the game, potentially showing a confirmation dialog.

```typescript
const didQuit = await RundotGameAPI.requestPopOrQuit({
  reason: 'user-pressed-back',
})
```

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `options.reason` | `string` | No | Reason for quitting |
| `options.forceClose` | `boolean` | No | Skip confirmation and force close |

The options object accepts arbitrary additional keys beyond `reason` and `forceClose` (the type carries an index signature `[key: string]: any`); any extra keys are forwarded to the host.

**Returns:** `boolean`, `true` if the quit/pop was successful.

---

## Best Practices

* **Save state before navigating.** Both `navigateToGame` and `pushAppAsync` unmount your game. Persist anything important to storage first.
* **Check G2G context on every boot.** Your game can be launched normally or via G2G, so always check `context.g2gLaunch` and `context.g2gReturn` and handle both paths.
* **Keep context payloads small.** G2G context is held in session memory. Use IDs and short strings; fetch large data from your backend.
* **Don't chain G2G navigations deeply.** Only one level of return context is preserved. If you need multi-step flows, use stack navigation instead.
