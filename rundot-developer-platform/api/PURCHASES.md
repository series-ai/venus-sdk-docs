# Purchases API

Sell to players for real money: direct purchases and subscriptions. The SDK handles the platform billing flows; your game requests the purchase and grants what it buys.

To give your game its own currencies, such as coins it hands out and gems it sells, use the [Currency API](CURRENCY.md). Sell currency packs and price items in a currency with the [Shop API](SHOP.md).

{% hint style="warning" %}
All SDK methods can reject; unhandled rejections crash the app. Always wrap SDK calls in `try/catch` or attach a `.catch()` handler. See [Error Handling](../error-handling.md) for details.
{% endhint %}

{% hint style="warning" %}
**RUN Bits is deprecated.** `getHardCurrencyBalance`, `spendCurrency`, `openStore` and `getCurrencyIcon` still work for existing games. New games should use [game currencies](CURRENCY.md) instead. See [Deprecated: RUN Bits](#deprecated-run-bits).
{% endhint %}

## Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// Sell a gem pack for real money. The shop item is priced on a platform
// price tier and grants the "gems" currency (see SHOP.md).
const result = await RundotGameAPI.shop.purchase('gems_100', crypto.randomUUID())
if (result.success) {
  const gems = await RundotGameAPI.currency.getBalance('gems')
  updateBalanceUI(gems)
}
```

## Complete Purchase Flow

Buy an item priced in a game currency. When the player is short, the purchase rejects with `insufficient_currency` and opens no store, so the game shows its own pack screen.

```typescript
async function purchaseItem(itemId: string) {
  // One key per intended purchase. Reuse it if you retry.
  const idempotencyKey = crypto.randomUUID()
  try {
    const result = await RundotGameAPI.shop.purchase(itemId, idempotencyKey)
    if (!result.success) {
      return { success: false, reason: 'cancelled' }
    }

    await RundotGameAPI.analytics.recordCustomEvent('purchase_complete', {
      itemId,
      price: result.order.finalPrice.value,
    })
    return { success: true, order: result.order }
  } catch (error) {
    if (error.code === 'insufficient_currency') {
      // error.currencyId and error.deficit say what is missing.
      showGemPacks(error.currencyId, error.deficit)
      return { success: false, reason: 'insufficient' }
    }
    return { success: false, reason: 'error', error }
  }
}
```

You can use `hasUserMadePurchase` to check if the user has ever made a purchase on RUN. You could use this information to adjust prices in your store, or show certain bundles only to non-spenders

## Subscription Paywall with Checkout Flow

```typescript
import { useEffect, useState } from 'react';
import RundotGameAPI from '@series-inc/rundot-game-sdk/api';
import {
  RunSubscriptionsResponse,
  SubscriptionTier,
  SubscriptionInterval,
} from '@series-inc/rundot-game-sdk';

function Paywall() {
  const [subscriptions, setSubscriptions] = useState<RunSubscriptionsResponse>({});

  // Fetch all subscriptions across all tiers, or pass a tier to filter
  useEffect(() => {
    RundotGameAPI.iap
      .getSubscriptions() // optionally pass a tier: getSubscriptions('CORE') if you want just CORE subscriptions
      .then(setSubscriptions);
  }, []);

  // Trigger the checkout flow for a given tier + interval
  const handlePurchase = async (tier: SubscriptionTier, interval: SubscriptionInterval) => {
    const result = await RundotGameAPI.iap.purchaseSubscription(tier, interval);
    if (result.success) {
      await RundotGameAPI.popups.showToast('Thanks for subscribing!');
    } else {
      // handle error
    }
  };

  return (
    <div>
      {Object.entries(subscriptions).map(([tier, packages]) => (
        <div key={tier}>
          <h2>{tier}</h2>
          {packages.map((sub) => (
            <button
              key={sub.interval}
              onClick={() => handlePurchase(tier as SubscriptionTier, sub.interval)}
            >
              <strong>{sub.description}</strong>
              <span>
                {sub.currencyCode} {sub.price} / {sub.interval}
              </span>
            </button>
          ))}
        </div>
      ))}
    </div>
  );
}

export default Paywall;
```

## Checking Subscription Status
Use isUserSubscribed to gate content or features behind a subscription tier. This method respects tier hierarchy: if a user has a higher tier than the one being checked, it returns true. The tier hierarchy is (lowest to highest) Lite, Core, Plus, Prime, Ultimate
```typescript
// Returns true if the user has CORE, PLUS, PRIME, or ULTIMATE
const hasCoreAccess = await RundotGameAPI.iap.isUserSubscribed('CORE');

// Returns true only if the user has ULTIMATE
const hasUltimateAccess = await RundotGameAPI.iap.isUserSubscribed('ULTIMATE');

// Example: gate a feature behind PLUS or higher
if (await RundotGameAPI.iap.isUserSubscribed('PLUS')) {
  unlockPlusFeatures();
} else {
  showUpgradePrompt();
}
```

## API Reference

The deprecated RUN Bits methods are listed under [Deprecated: RUN Bits](#deprecated-run-bits).

<table><thead><tr><th width="276.2265625">Method</th><th>Returns</th><th>Description</th></tr></thead><tbody><tr><td><p><code>isUserSubscribed(</code></p><p><code>tier)</code></p></td><td><code>Promise&#x3C;boolean></code></td><td>Check if the user has a certain subscription tier. Will also return true if the user has a higher subscription tier.</td></tr><tr><td><p><code>getSubscriptions(</code></p><p><code>tier?)</code></p></td><td><code>Promise&#x3C;RunSubscriptionsResponse></code></td><td>Get a list of subscriptions available by tier. Use these to show a paywall to the user. You can optionally pass a tier to this method to get subscriptions for that tier only.</td></tr><tr><td><code>purchaseSubscription(tier, interval)</code></td><td><code>Promise&#x3C;PurchaseSubscriptionResponse></code></td><td>Trigger a checkout flow for a given subscription (identified by its tier and interval). Rejects with a <code>RundotApiError</code> (<code>UNSUPPORTED_SUBSCRIPTION_INTERVAL</code>) if the tier does not offer that interval — LITE is weekly-only.</td></tr><tr><td><code>hasUserMadePurchase()</code></td><td><code>Promise&#x3C;boolean></code></td><td>Check if the user has ever made a purchase on RUN</td></tr><tr><td><code>listDirectPurchaseSkus()</code></td><td><code>Promise&#x3C;DirectPurchaseSku[]></code></td><td>List your game's active real-money items as a per-store pricing view derived from your tagged shop config. Always scoped to the running game — there is no way to read another game's items. Read-only — author these in <code>shop.config.json</code> and buy them with <code>shop.purchase</code>. See <a href="#direct-purchase-catalog">Direct Purchase Catalog</a>.</td></tr></tbody></table>

## Direct Purchase Catalog

Direct purchases are **real-money** products (FIAT, billed through the platform store — App Store, Google Play, Steam, or web checkout), unlike a [`game_currency`](SHOP.md#selling-for-a-game-currency) price, which spends one of your game's currencies. The platform handles billing, fulfillment, and refunds server-side.

{% hint style="warning" %}
**This catalog is a derived, read-only view. You do not author it here.**

A real-money item is a normal shop item whose price pins a platform price tier:

```json
{
  "itemId": "sword",
  "price": { "type": "direct_purchase", "value": "tier_499" },
  "entitlements": [{ "entitlementId": "sword", "quantity": 1, "consumable": false }]
}
```

Put that in `rundot/shop.config.json`, upload the server config, and point a tag
at it. This catalog is then generated from that tagged config. See
[SHOP.md](SHOP.md#selling-for-real-money).

**Buy with `RundotGameAPI.shop.purchase(itemId, idempotencyKey)`**, not with an
IAP method. There is no `iap.purchaseDirectSku`.
{% endhint %}

### Key Architecture: File-Only Configuration

- **No Store Console or Dashboard Setup**: Developers do **not** configure products or SKUs on platforms like Google Play or the App Store. File configuration in your project is all that is necessary. RUN operates a universal platform price ladder where all store products are pre-provisioned and shared across all games.
- **How SKUs are Provisioned**: SKUs are never created individually per game. Instead, your game pins an item in `rundot/shop.config.json` to a platform `tierId` (e.g., `tier_099`, `tier_499`). When you deploy or upload your server config (`rundot game upload-server-config`), the platform automatically resolves the store products, handles checkout, and fulfills entitlements server-side.
- **Supported Storefronts (Web, iOS, Android, Steam)**: All platform price tiers are live across **Web**, **iOS**, and **Android**, plus Steam. Web checkout works out of the box with zero extra configuration.
- **Sandbox Testing in Playground**: In local Playground and preview environments, direct purchases operate in sandbox mode, allowing you to test checkout, order completion, and entitlement grants end-to-end without real charges. Checkout opens the same RUN test store page as `iap.openStore()`, outside the game: over Studio in a RUN Studio preview, or as an overlay on your local page. A Studio preview opened in its own tab, and the `local` emulator target, reject direct purchases with `direct-purchase-unavailable`.

### Standard Platform Price Ladder

The following rungs are pre-provisioned and available across Web, iOS, Android, and Steam:

| Tier ID | Nominal USD | Supported Storefronts |
|---|---|---|
| `tier_099` | $0.99 | Web, iOS, Android, Steam |
| `tier_199` | $1.99 | Web, iOS, Android, Steam |
| `tier_299` | $2.99 | Web, iOS, Android, Steam |
| `tier_399` | $3.99 | Web, iOS, Android, Steam |
| `tier_499` | $4.99 | Web, iOS, Android, Steam |
| `tier_599` | $5.99 | Web, iOS, Android, Steam |
| `tier_699` | $6.99 | Web, iOS, Android, Steam |
| `tier_799` | $7.99 | Web, iOS, Android, Steam |
| `tier_899` | $8.99 | Web, iOS, Android, Steam |
| `tier_999` | $9.99 | Web, iOS, Android, Steam |
| `tier_1099` | $10.99 | Web, iOS, Android, Steam |
| `tier_1199` | $11.99 | Web, iOS, Android, Steam |
| `tier_1299` | $12.99 | Web, iOS, Android, Steam |
| `tier_1399` | $13.99 | Web, iOS, Android, Steam |
| `tier_1499` | $14.99 | Web, iOS, Android, Steam |
| `tier_1599` | $15.99 | Web, iOS, Android, Steam |
| `tier_1699` | $16.99 | Web, iOS, Android, Steam |
| `tier_1799` | $17.99 | Web, iOS, Android, Steam |
| `tier_1899` | $18.99 | Web, iOS, Android, Steam |
| `tier_1999` | $19.99 | Web, iOS, Android, Steam |
| `tier_2099` | $20.99 | Web, iOS, Android, Steam |
| `tier_2199` | $21.99 | Web, iOS, Android, Steam |
| `tier_2299` | $22.99 | Web, iOS, Android, Steam |
| `tier_2399` | $23.99 | Web, iOS, Android, Steam |
| `tier_2499` | $24.99 | Web, iOS, Android, Steam |
| `tier_2599` | $25.99 | Web, iOS, Android, Steam |
| `tier_2699` | $26.99 | Web, iOS, Android, Steam |
| `tier_2799` | $27.99 | Web, iOS, Android, Steam |
| `tier_2899` | $28.99 | Web, iOS, Android, Steam |
| `tier_2999` | $29.99 | Web, iOS, Android, Steam |
| `tier_3499` | $34.99 | Web, iOS, Android, Steam |
| `tier_3999` | $39.99 | Web, iOS, Android, Steam |
| `tier_4499` | $44.99 | Web, iOS, Android, Steam |
| `tier_4999` | $49.99 | Web, iOS, Android, Steam |
| `tier_5499` | $54.99 | Web, iOS, Android, Steam |
| `tier_5999` | $59.99 | Web, iOS, Android, Steam |
| `tier_6499` | $64.99 | Web, iOS, Android, Steam |
| `tier_6999` | $69.99 | Web, iOS, Android, Steam |
| `tier_7499` | $74.99 | Web, iOS, Android, Steam |
| `tier_7999` | $79.99 | Web, iOS, Android, Steam |
| `tier_8499` | $84.99 | Web, iOS, Android, Steam |
| `tier_8999` | $89.99 | Web, iOS, Android, Steam |
| `tier_9499` | $94.99 | Web, iOS, Android, Steam |
| `tier_9999` | $99.99 | Web, iOS, Android, Steam |

Use `listDirectPurchaseSkus` when you want raw per-store pricing. For rendering
a storefront, prefer `RundotGameAPI.shop.getCatalog()` — it is per item, it
carries names, assets, and sale prices, and it respects your version tag.

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const skus = await RundotGameAPI.iap.listDirectPurchaseSkus()
for (const sku of skus) {
  console.log(sku.sku, sku.itemId, sku.nominalUsd, sku.grant.entitlementId)
}
```

{% hint style="info" %}
The catalog is always scoped to **your** game. `listDirectPurchaseSkus` takes no
argument — there is no way to list another game's items.

Earlier SDK versions accepted a `gameId` argument. It is now ignored, so
existing code keeps working, but it no longer selects the game and will be
removed in the next major version. Remove it when convenient.

`sku` on each row is the **price-tier id**, not a per-game id, because the
underlying store products are shared across games. Two of your items pinned to
the same tier therefore produce two rows with the same `sku`, distinguished by
`itemId`. That is also why this view cannot replace `shop.getCatalog()` for
merchandising.
{% endhint %}

### `DirectPurchaseSku`

Exported from the package root, `@series-inc/rundot-game-sdk` (not the `/api` subpath), along with `DirectPurchaseStorePrice`, `DirectPurchaseStorePlatform`, and `DirectPurchaseGrantKind`.

<table><thead><tr><th>Field</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>sku</code></td><td><code>string</code></td><td>The platform <strong>price-tier id</strong> (for example <code>tier_499</code>) — the same value the shop order reports as <code>directPurchase.sku</code>. Store products are shared across games, so this is not unique per item.</td></tr><tr><td><code>itemId</code></td><td><code>string?</code></td><td>The shop item this row was derived from. Use it to tell apart two items pinned to the same tier.</td></tr><tr><td><code>grants</code></td><td><code>DirectPurchaseGrant[]?</code></td><td><strong>Every</strong> entitlement the item grants. Prefer this over <code>grant</code>, which is only the first — a real-money item may grant several things, and rendering just the first understates what the player is paying for.</td></tr><tr><td><code>gameId</code></td><td><code>string</code></td><td>The game this row belongs to.</td></tr><tr><td><code>tierId</code></td><td><code>string</code></td><td>The price tier, same value as <code>sku</code>.</td></tr><tr><td><code>nominalUsd</code></td><td><code>number</code></td><td>Nominal USD price (for display; the store of record sets the actual charge).</td></tr><tr><td><code>storePrices</code></td><td><code>DirectPurchaseStorePrice[]</code></td><td>Per-store pricing entries (see below).</td></tr><tr><td><code>grant</code></td><td><code>{ entitlementId: string; quantity: number; kind: DirectPurchaseGrantKind }</code></td><td>What a completed purchase grants. <code>kind</code> is <code>'consumable'</code> (spent on use, can be bought again) or <code>'durable'</code> (permanent unlock).</td></tr></tbody></table>

### `DirectPurchaseStorePrice`

One entry per store the SKU is sold on. `platform` is `'web' | 'ios' | 'android' | 'steam' | 'telegram'`; the other fields are optional and platform-specific (e.g. `appStoreProductId` on iOS, `playProductId` on Android, `stars` on Telegram). Use the optional `displayPrice` when present for localized price display.

## Subscription Types

These types are exported from the package root, `@series-inc/rundot-game-sdk` (not the `/api` subpath).

### `SubscriptionTier`

The canonical tier union accepted by `isUserSubscribed`, `getSubscriptions`, and `purchaseSubscription`. Lowest to highest: `'LITE'`, `'CORE'`, `'PLUS'`, `'PRIME'`, `'ULTIMATE'`.

```typescript
type SubscriptionTier = 'LITE' | 'CORE' | 'PLUS' | 'PRIME' | 'ULTIMATE';
```

### `SubscriptionInterval`

The billing interval passed to `purchaseSubscription` and returned on each `RunSubscription`. The accepted values are lowercase string literals.

```typescript
type SubscriptionInterval = 'weekly' | 'monthly' | 'annual';
```

{% hint style="warning" %}
The uppercase labels in the Offerings tables below (WEEKLY/MONTHLY/ANNUAL) are display-only. Pass the lowercase literals (`'weekly'`, `'monthly'`, `'annual'`) to the API.
{% endhint %}

{% hint style="info" %}
Not every tier offers every interval. **LITE is weekly-only** — it has no monthly or annual plan. `purchaseSubscription` rejects with a `RundotApiError` (code `UNSUPPORTED_SUBSCRIPTION_INTERVAL`) before any checkout if you request an interval a tier doesn't offer, so drive your paywall off the packages returned by `getSubscriptions` rather than assuming all three intervals exist. The other tiers (CORE, PLUS, PRIME, ULTIMATE) offer all three.
{% endhint %}

### `RunSubscription`

One purchasable subscription package (a single tier + interval combination), as returned by `getSubscriptions`.

<table><thead><tr><th>Field</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>currencyCode</code></td><td><code>string</code></td><td>Currency code for the subscription price.</td></tr><tr><td><code>interval</code></td><td><code>SubscriptionInterval</code></td><td>The billing interval. <code>'weekly'</code> charges the buyer weekly.</td></tr><tr><td><code>price</code></td><td><code>number</code></td><td>The price, in the units of <code>currencyCode</code>.</td></tr><tr><td><code>description</code></td><td><code>string</code></td><td>The product description.</td></tr></tbody></table>

### `RunSubscriptionsResponse`

The shape `getSubscriptions` resolves to: a map keyed by tier name, where each value is an array of `RunSubscription` packages (one per interval).

```typescript
interface RunSubscriptionsResponse {
  [tier: string]: RunSubscription[];
}
```

### `PurchaseSubscriptionResponse`

The shape `purchaseSubscription` resolves to. `success` is `true` on a completed checkout and `false` on cancel or error.

```typescript
interface PurchaseSubscriptionResponse {
  success: boolean;
}
```

---

## Subscription Offerings

### Tier: LITE

LITE is the entry tier and is **weekly-only** — there is no monthly or annual plan. `purchaseSubscription('LITE', 'monthly')` / `('LITE', 'annual')` reject with `UNSUPPORTED_SUBSCRIPTION_INTERVAL`.

<table><thead><tr><th>Interval</th><th>Price</th></tr></thead><tbody><tr><td>WEEKLY</td><td>$0.99</td></tr></tbody></table>

```ts
// Returns true if the user has LITE or higher
const hasLiteAccess = await RundotGameAPI.iap.isUserSubscribed('LITE');
```

```ts
RundotGameAPI.iap.getSubscriptions() // optionally pass a tier: getSubscriptions('LITE') if you want just LITE subscriptions

// LITE only offers the weekly interval
const result = await RundotGameAPI.iap.purchaseSubscription('LITE', 'weekly');
```

---

### Tier: CORE

<table><thead><tr><th>Interval</th><th>Price</th></tr></thead><tbody><tr><td>WEEKLY</td><td>$1.99</td></tr><tr><td>MONTHLY</td><td>$7.99</td></tr><tr><td>ANNUAL</td><td>$79.99</td></tr></tbody></table>

```ts
// Returns true if the user has CORE or higher
const hasCoreAccess = await RundotGameAPI.iap.isUserSubscribed('CORE');
```

```ts
RundotGameAPI.iap.getSubscriptions() // optionally pass a tier: getSubscriptions('CORE') if you want just CORE subscriptions

const result = await RundotGameAPI.iap.purchaseSubscription('CORE', 'weekly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('CORE', 'monthly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('CORE', 'annual');
```

---

### Tier: PLUS

<table><thead><tr><th>Interval</th><th>Price</th></tr></thead><tbody><tr><td>WEEKLY</td><td>$2.99</td></tr><tr><td>MONTHLY</td><td>$11.99</td></tr><tr><td>ANNUAL</td><td>$119.99</td></tr></tbody></table>

```ts
// Returns true if the user has PLUS or higher
const hasPlusAccess = await RundotGameAPI.iap.isUserSubscribed('PLUS');
```

```ts
RundotGameAPI.iap.getSubscriptions() // optionally pass a tier: getSubscriptions('PLUS') if you want just PLUS subscriptions

const result = await RundotGameAPI.iap.purchaseSubscription('PLUS', 'weekly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('PLUS', 'monthly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('PLUS', 'annual');
```

---

### Tier: PRIME

<table><thead><tr><th>Interval</th><th>Price</th></tr></thead><tbody><tr><td>WEEKLY</td><td>$9.99</td></tr><tr><td>MONTHLY</td><td>$34.99</td></tr><tr><td>ANNUAL</td><td>$299.99</td></tr></tbody></table>

```ts
// Returns true if the user has PRIME or higher
const hasPrimeAccess = await RundotGameAPI.iap.isUserSubscribed('PRIME');
```

```ts
RundotGameAPI.iap.getSubscriptions() // optionally pass a tier: getSubscriptions('PRIME') if you want just PRIME subscriptions

const result = await RundotGameAPI.iap.purchaseSubscription('PRIME', 'weekly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('PRIME', 'monthly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('PRIME', 'annual');
```

---

### Tier: ULTIMATE

<table><thead><tr><th>Interval</th><th>Price</th></tr></thead><tbody><tr><td>WEEKLY</td><td>$14.99</td></tr><tr><td>MONTHLY</td><td>$39.99</td></tr><tr><td>ANNUAL</td><td>$349.99</td></tr></tbody></table>

```ts
// Returns true if the user has ULTIMATE or higher
const hasUltimateAccess = await RundotGameAPI.iap.isUserSubscribed('ULTIMATE');
```

```ts
RundotGameAPI.iap.getSubscriptions() // optionally pass a tier: getSubscriptions('ULTIMATE') if you want just ULTIMATE subscriptions

const result = await RundotGameAPI.iap.purchaseSubscription('ULTIMATE', 'weekly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('ULTIMATE', 'monthly');
// or
const result = await RundotGameAPI.iap.purchaseSubscription('ULTIMATE', 'annual');
```

## Best Practices

* Generate one `idempotencyKey` per intended purchase and reuse it on every retry. For real-money items this is what stops a second charge.
* Gate every grant on `result.success`. A dismissed checkout resolves with `success: false`; keep it quiet.
* Show the player's balance and the price before they buy. Read balances with `RundotGameAPI.currency.getBalance`.
* Handle `insufficient_currency` by showing your own pack screen. The host opens no store for game currencies.
* Combine with `RundotGameAPI.analytics` to attribute purchases by item.

## Deprecated: RUN Bits

{% hint style="warning" %}
RUN Bits, the platform hard currency, is deprecated. The methods below still work for existing games, and nothing is switched off. New games should not use them: declare [game currencies](CURRENCY.md), sell them and price items in them with the [Shop API](SHOP.md).
{% endhint %}

| Deprecated | Use instead |
|---|---|
| `iap.getHardCurrencyBalance()` | `currency.getBalance(currencyId)` |
| `iap.spendCurrency(productId, amount, options?)` | `shop.purchase(itemId, idempotencyKey)` on an item with a [`game_currency` price](SHOP.md#selling-for-a-game-currency), or `currency.spend(currencyId, amount, idempotencyKey)` |
| `iap.openStore()` | Your own pack screen of [real-money shop items](SHOP.md#selling-for-real-money) that grant your premium currency |
| `iap.getCurrencyIcon(options?)` | The `icon` you declare in `rundot/currencies.config.json`, loaded from your own bundle |

<table><thead><tr><th width="276.2265625">Method</th><th>Returns</th><th>Description</th></tr></thead><tbody><tr><td><code>getHardCurrencyBalance()</code></td><td><code>Promise&#x3C;number></code></td><td>The player's RUN Bits balance.</td></tr><tr><td><code>spendCurrency(productId, amount, options?)</code></td><td><code>Promise&#x3C;SpendCurrencyResult></code></td><td>Spend RUN Bits on an item. Opens the RUN Bits store first if the player is short.</td></tr><tr><td><code>openStore()</code></td><td><code>Promise&#x3C;OpenStoreResult></code></td><td>Open the RUN Bits store. Resolves when it closes.</td></tr><tr><td><code>getCurrencyIcon(options?)</code></td><td><code>Promise&#x3C;{ base64Data: string }></code></td><td>The RUN Bits icon as raw base64. Wrap it in a data URI (<code>'data:image/png;base64,' + icon.base64Data</code>).</td></tr></tbody></table>

### `spendCurrency(productId, amount, options?)`

The optional `options` (`SpendCurrencyOptions`, exported from `@series-inc/rundot-game-sdk`):

<table><thead><tr><th>Field</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>screenName</code></td><td><code>string</code></td><td>Screen or route name. Analytics only.</td></tr><tr><td><code>description</code></td><td><code>string</code></td><td>Short label of what is being bought. Shown in the host's confirmation dialog.</td></tr><tr><td><code>beneficiaryId</code></td><td><code>string</code></td><td><strong>Deprecated.</strong> Ignored for payment; only compared against the author of <code>contentEntryId</code> and logged.</td></tr><tr><td><code>contentEntryId</code></td><td><code>string</code></td><td>Story-level UGC entry id the spend buys. In a game with creator revenue share, the server pays that entry's author; without it the game owner is paid.</td></tr></tbody></table>

It resolves to a `SpendCurrencyResult`: `success: boolean`, plus `error?: string` when `success` is `false`. The only stable `error` value is `'USER_CANCELLED'` (the player declined the dialog; nothing was charged). It does not return a balance.

Games built with an older SDK receive a declined confirmation as a rejected promise whose `message` is `'USER_CANCELLED'`. Always check `success` before granting anything.

### `openStore()`

Resolves to an `OpenStoreResult` once the store closes: `purchased: boolean`, `purchasedPackageId?: string`, and `newBalance: number` (the refreshed RUN Bits balance).

Outside production it opens the RUN Bits test store, which uses Stripe test cards. It rejects with `UNAVAILABLE` on the `local` emulator target and in a Studio preview opened in its own tab. If your page sets its own Content-Security-Policy, allow the store origin in `frame-src`: `https://run.world` for `playground`, `https://run-world--staging.expo.app` for `staging`, `https://run-world--development.expo.app` for `dev`.

### `getCurrencyIcon(options?)`

Options: `variant` (`'gradient'` default, or the tintable `'mono'`) and `size` (`'xs'` ≤16px, `'sm'` 16–24px, `'md'` 24–48px and the default, `'detail'` ≥48px). Older RUN app versions may ignore the options.


The `telegram` store value is reserved. The Telegram Mini App and Stars adapter
were removed before launch. RUN does not provide Telegram checkout.
