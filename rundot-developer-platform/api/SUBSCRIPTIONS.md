# Subscriptions API (closed beta)

> **Closed beta.** Players can buy subscriptions only in first-party games and in
> games the RUN team approves. To request access, message us on the
> [RUN creators Discord](https://discord.gg/rundotcreators) with your game ID.

Players subscribe weekly to the creator of your game. One subscription covers
all of that creator's games. `RundotGameAPI.subscriptions` lets your game read
the creator's offer, read the player's status, listen for status changes, open
the host subscription sheet, and open subscription management.

The RUN host owns checkout, price display, and store billing. Your game never
handles payment. Use the status to unlock what a subscriber gets.

This API is different from the RUN VIP subscriptions in the
[Purchases API](PURCHASES.md) (`RundotGameAPI.iap.getSubscriptions()` and
`purchaseSubscription()`). The short name for this API is "subs".

## Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const offer = await RundotGameAPI.subscriptions.getOffer()

if (offer.status.entitled) {
  unlockSubscriberPerks(offer.status.includedTierIds)
} else if (offer.canPurchaseHere && offer.tiers.some((tier) => tier.available)) {
  showSubscribeButton(offer.tiers)
}

const stop = RundotGameAPI.subscriptions.onStatusChange((status) => {
  if (status.entitled) unlockSubscriberPerks(status.includedTierIds)
  else lockSubscriberPerks()
})
// Call stop() when the screen closes.
```

## Methods

| Method | Returns | Capability gate |
| --- | --- | --- |
| `getOffer()` | `Promise<SubsOffer>` | none |
| `getStatus()` | `Promise<SubsStatus>` | none |
| `onStatusChange(callback)` | `() => void` (stops the listener) | none |
| `subscribe(options?)` | `Promise<SubsSubscribeOutcome>` | `subscriptions` |
| `openManage()` | `Promise<void>` | none |

### `getOffer()`

Gets the subscription offer of this game's creator, and the player's status for
that creator.

```typescript
interface SubsOffer {
  creatorId: string
  creatorName: string
  /** True when the player can start a subscription on this device now. */
  canPurchaseHere: boolean
  /** True when the player can change tier here. */
  canChangeTier?: boolean
  /** Why a purchase is blocked, or null. See "Block reasons". */
  blockReason: string | null
  /** Available tiers, low price first, plus the player's own retired tier. */
  tiers: SubsTierInfo[]
  status: SubsStatus
  /** Server time (ISO 8601) when the offer was read. */
  serverNow: string
}

interface SubsTierInfo {
  id: string
  title: string
  /** The perks text of this tier for this game. */
  perks: string
  priceLevelId: string // for example 'w499'
  usdCents: number
  period: 'week'
  /** False for a retired tier that the player still has. */
  available: boolean
  /** The store price for the player's region, when the host loaded it. */
  localizedPrice?: string
}
```

A blocked purchase does not cause an error. The offer comes back with
`canPurchaseHere: false` and a `blockReason`. Show the tiers or hide the
subscribe button, but do not call `subscribe()`.

### `getStatus()`

Gets the player's status for this game's creator. Status reads work in all
rollout modes. A player who has access keeps it when new sales stop.

```typescript
type SubsState =
  | 'none'
  | 'active'
  | 'cancelled'      // will not renew; access continues until the period ends
  | 'grace'
  | 'billing_retry'
  | 'paused'
  | 'expired'
  | 'refunded'

interface SubsStatus {
  /** True while the player has access. Use this field to unlock perks. */
  entitled: boolean
  /** The player's tier, or null when not entitled. */
  tierId: string | null
  /** The player's tier and every lower tier it includes. */
  includedTierIds: string[]
  /** A tier change that starts at the next renewal, or null. */
  pendingTierId: string | null
  state: SubsState
  renewsAt: string | null    // ISO 8601
  endsAt: string | null      // ISO 8601
  /**
   * The access deadline (ISO 8601). Null when there is no subscription, when the
   * store reports no access, or when access has no end. It can stay set after
   * access ends: when the deadline passes, the status has `entitled: false`,
   * `state: 'expired'` and the same `accessUntil`.
   */
  accessUntil: string | null
  /** The store that bills the subscription, or null (for example, a complimentary plan). */
  store: 'app_store' | 'play_store' | 'stripe' | null
  canPurchaseHere: boolean
}
```

Use `entitled` and `includedTierIds` to decide access. A non-null `accessUntil`
does not mean that the player has access. Do not compare `accessUntil` with the
device clock yourself: the host does this with the server time and sends a new
status when access ends.

### `onStatusChange(callback)`

Calls `callback` with a new `SubsStatus` each time the player's status for this
creator changes. Changes include a purchase, a renewal, a cancellation, a store
refund, an account change, and the end of access at `accessUntil` (also when the
device is offline). The function returns a function that stops the listener.

In the RUN app, the host pushes each change. You can add the listener before you
call `getOffer()` or `getStatus()`: the SDK reads the status once to connect this
game to its creator.

### `subscribe(options?)`

Opens the host subscription sheet. The player selects a tier and pays in the
sheet. Pass `tierId` to select a tier first.

```typescript
interface SubsSubscribeOptions {
  tierId?: string
}

type SubsSubscribeOutcome =
  | { outcome: 'subscribed' | 'changed' | 'scheduled_change'; status: SubsStatus }
  | { outcome: 'cancelled'; status: SubsStatus }
```

| Outcome | Meaning |
| --- | --- |
| `subscribed` | The player has a new subscription. |
| `changed` | The player changed tier now. |
| `scheduled_change` | The tier change starts at the next renewal (`status.pendingTierId`). |
| `cancelled` | The player closed the sheet without a purchase. |

The sheet shows purchase errors to the player and stays open, so most errors
end as `cancelled` after the player closes the sheet. The promise rejects only
in these cases:

| Code | When |
| --- | --- |
| `CAPABILITY_DISABLED` | The platform has no subscriptions. The sheet does not open. |
| `SUBS_NOT_ENABLED` | Subscriptions are not available for this game, the server refuses the sale, or the game closes or changes while the sheet is open. |
| `SUBS_PURCHASE_IN_PROGRESS` | A subscription sheet is already open, for example after a second `subscribe()` call before the first one ends. No second sheet opens. The first call still gets its result. |
| `PURCHASE_FAILED` | The sheet did not load, for example because of a network error. The message tells the player to refresh the page and try again. |

The call has no timeout, because the player can stay in the sheet for a long
time.

```typescript
import { RundotApiError } from '@series-inc/rundot-game-sdk'

try {
  const result = await RundotGameAPI.subscriptions.subscribe({ tierId: 'supporter' })
  if (result.outcome !== 'cancelled' && result.status.entitled) {
    unlockSubscriberPerks(result.status.includedTierIds)
  }
} catch (err) {
  if (err instanceof RundotApiError && err.code === 'CAPABILITY_DISABLED') {
    hideSubscribeButton()
  } else if (err instanceof RundotApiError && err.code === 'SUBS_PURCHASE_IN_PROGRESS') {
    // A sheet is already open. The first subscribe() call gets the result.
  } else {
    throw err
  }
}
```

### `openManage()`

Opens the host view where the player manages their subscriptions. The view opens
over the game. The call rejects with `AUTH_REQUIRED` when the player has no
signed-in account with a username.

## Capability gating

Check `RundotGameAPI.system.getEnvironment().capabilities.subscriptions` before
you show a subscribe button. When the value is `false`, `subscribe()` rejects
with `CAPABILITY_DISABLED` and does not open the sheet. The other methods are not
gated: a player on that platform can still read their status and keep their
perks. Today Steam and Fire TV report `subscriptions: false`. See the
[Environment API](ENVIRONMENT.md).

```typescript
const { capabilities } = RundotGameAPI.system.getEnvironment()
const offer = await RundotGameAPI.subscriptions.getOffer()
const canSell = capabilities.subscriptions !== false && offer.canPurchaseHere
```

## Error codes

Rejections are `RundotApiError` objects. Read `err.code`. See
[Error Handling](../error-handling.md).

| Code | When |
| --- | --- |
| `CAPABILITY_DISABLED` | `subscribe()` on a platform with `capabilities.subscriptions: false`. In Playground, `subscribe()` and `openManage()`. |
| `SUBS_NOT_ENABLED` | No offer for this game (the game is not found or has no owner), the server refuses the sale, or the active game changed during the call. |
| `AUTH_REQUIRED` | The player has no signed-in account, or the account changed during the call. |
| `SUBS_UNKNOWN_TIER` | The tier does not exist or is no longer sold. |
| `SUBS_CAP_REACHED` | The player has the maximum number of active subscriptions. |
| `SUBS_PURCHASE_IN_PROGRESS` | Another subscription checkout of this player is in progress, or a subscription sheet is already open. |
| `SUBS_TOO_MANY_CHECKOUTS` | The player started too many checkouts in a short time. Try again later. |
| `SUBS_WRONG_RAIL` | The subscription is billed by a different store. The player must manage it on that store. |
| `SUBS_CHANGE_NOT_SUPPORTED` | A tier change is not available on this store. |
| `PURCHASE_PENDING` | The store is still processing the purchase. Access starts when it completes. |
| `PURCHASE_FAILED` | The purchase did not complete, or the subscription sheet did not load. |

In the RUN app, the subscription sheet shows the checkout errors
(`SUBS_UNKNOWN_TIER` to `PURCHASE_FAILED` above) to the player. They do not
reject `subscribe()`. There are two exceptions: a `subscribe()` call while a
sheet is open rejects with `SUBS_PURCHASE_IN_PROGRESS`, and a sheet that does
not load rejects with `PURCHASE_FAILED`. See `subscribe(options?)` above.

## Block reasons

`offer.blockReason` tells why `canPurchaseHere` is `false`:

| Reason | Meaning |
| --- | --- |
| `rollout_off`, `rollout_invalid` | RUN does not sell subscriptions now. |
| `store_disabled` | Subscriptions are not sold through this device's store. |
| `curated_channel` | This channel (for example, Steam or Fire TV) does not sell subscriptions. |
| `game_not_approved` | This game is not approved for subscription sales (closed beta). |
| `game_not_published` | The game is not listed. |
| `creator_inactive` | The creator's account is not active. |
| `creator_paused` | The creator paused new sales (`rundot subs pause`). |
| `no_offering` | The creator's public configs declare no tier that sells. |

## Perks in entitlements

A tier can give `whileEntitled` entitlements. While the player is entitled, each
such entitlement of their tier and of the lower tiers it includes shows in
[Entitlements API](ENTITLEMENTS.md) reads for this game: quantity 1,
non-consumable, and it expires at `accessUntil`. The server derives it at read
time and does not write it. A consume of it is rejected because it is not
consumable. When access ends, it stops showing. Read entitlements again after
`onStatusChange` reports a change.

## Playground and mocks

| Environment | Implementation | Behavior |
| --- | --- | --- |
| RUN app | host RPC | Full behavior. The host pushes status changes. |
| Playground (`rundotGamePlaygroundPlugin()`) | HTTP to the RUN backend | `getOffer()` and `getStatus()` read the real offer and status. `canPurchaseHere` is always `false`, in the offer and in each status. `subscribe()` and `openManage()` reject with `CAPABILITY_DISABLED`. `onStatusChange` has no push: it fires only when one of your reads returns a different status. |
| Local dev without Playground | mock | One mock tier (`supporter`, `w499`, `$4.99`), `canPurchaseHere: true`. `subscribe()` makes the player entitled at once and notifies listeners. `openManage()` does nothing. |

To test a subscriber in Playground, have a staff member or the creator give your
test account a complimentary plan (`rundot subs grant <userId> --tier <tierId>`,
see the [CLI reference](../cli-reference.md)), then read the status again.
