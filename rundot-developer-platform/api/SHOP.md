# Shop API

Browse your game's shop catalog from within your H5 game. The catalog is defined in your game's server config and uploaded via the existing server config pipeline.

Price items in your game's own currencies (`game_currency`, declared with the [Currency API](CURRENCY.md)) or in real money (`direct_purchase`). The `bucks` price (RUN Bits) is deprecated: existing items keep working and still upload (with a warning), but new items should use a game currency.

## Overview

The shop system uses your game's **server config** as the source of truth:

1. Define your shop catalog in `rundot/shop.config.json`
2. Upload it with `rundot game upload-server-config`. This prints the new config's `Id` — note it for the next step.
3. Point a release at that config so the storefront can resolve it: `rundot game update-release public --server-config-id <id>`. Uploading alone is **not** enough — the storefront reads the `public` release, so a config that no release references returns `404`.
4. The SDK reads the catalog at runtime via `RundotGameAPI.shop`

Each config upload creates a new immutable version. The storefront response includes a `configId` that pins the catalog to a specific version.

In [Playground](../playground.md#shop-and-entitlements-in-playground) the shop resolves the `private` release that the dev server's config upload repoints, so your local `rundot/shop.config.json` is what you see — and purchases are real on the target environment (persistent orders, currency debits, entitlement grants).

> **Publishing a live game?** Use the `rundot deploy` flow instead of pointing `public` by hand. `deploy` uploads your server config and lands it on a staging/in-review release; it's promoted to the `public` release through the normal review/approval step. `rundot game update-release` is the manual override, handy while developing and testing.

## Config Structure

### Recommended: `rundot/shop.config.json`

Place your shop config at `rundot/shop.config.json`. The file contains the shop configuration **directly** (no `shop` wrapping key):

```json
{
  "items": [
    {
      "itemId": "speed_boost",
      "name": "Speed Boost",
      "description": "Double movement speed for 60 seconds",
      "category": "consumable",
      "price": { "type": "game_currency", "value": "100", "currencyId": "coins" },
      "entitlements": [
        { "entitlementId": "speed_boost_effect", "quantity": 1, "consumable": true }
      ],
      "assets": { "icon": "speed_icon.png" },
      "unique": false,
      "active": true,
      "regions": [],
      "refundEligible": true,
      "refundWindowHours": 24,
      "tags": ["boost"],
      "sortOrder": 1,
      "releasedAt": null,
      "expiresAt": null
    }
  ],
  "sales": [
    {
      "saleId": "launch_sale",
      "targetId": "speed_boost",
      "discountType": "percentage",
      "discountValue": 25,
      "regions": [],
      "startsAt": 0,
      "endsAt": 4102444800000,
      "active": true
    },
    {
      "saleId": "episode_sale",
      "targetId": "episodes",
      "targetType": "collection",
      "discountType": "percentage",
      "discountValue": 20,
      "regions": [],
      "startsAt": 0,
      "endsAt": 4102444800000,
      "active": true,
      "itemFilter": { "tags": ["premium"] }
    }
  ],
  "collections": [
    {
      "collectionId": "episodes",
      "price": { "type": "game_currency", "value": "50", "currencyId": "coins" },
      "entitlement": { "consumable": false },
      "refundEligible": true,
      "refundWindowHours": 24,
      "items": [
        {
          "itemId": "ep-premium-1",
          "tags": ["premium"],
          "priceOverride": { "type": "game_currency", "value": "100", "currencyId": "coins" }
        }
      ]
    }
  ]
}
```

> Commit `rundot/` to your repo: it's project config like `package.json`, not a build artifact. It's env-agnostic and takes priority over legacy `config.{local,staging}.json` for any system it defines. `game.config.prod.json` is a separate file for local CLI metadata (`gameId`, `relativePathToDistFolder`); shop config does not go there.

### Also supported: legacy `config.json`

Add a `shop` key to your project's `config.json` (alongside `simulation`, etc.). Legacy layouts keep working indefinitely; run `rundot migrate-config` (with `--dry-run` to preview) to move them into `rundot/` automatically.

<details>

<summary>Legacy <code>config.json</code></summary>

```json
{
  "simulation": { ... },
  "shop": {
    "items": [ ... ],
    "sales": [ ... ],
    "collections": [ ... ]
  }
}
```

</details>

## Item Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `itemId` | string | Yes | - | Unique identifier within the game |
| `name` | string | Yes | - | Display name |
| `description` | string | Yes | - | Display description |
| `category` | enum | Yes | - | `consumable`, `non_consumable`, or `time_bound` |
| `price` | object | Yes | - | `{ type, value, currencyId? }`: see Price Structure |
| `entitlements` | array | Yes | - | What the player receives: see Entitlements |
| `assets` | object | No | `{}` | `{ thumbnail?, banner?, icon? }`: image identifiers |
| `unique` | boolean | No | `false` | If true, player can only own one |
| `active` | boolean | No | `false` | Whether the item is visible/purchasable |
| `regions` | string[] | No | `[]` | Region codes; empty = all regions |
| `refundEligible` | boolean | No | `true` | Whether refunds are allowed |
| `refundWindowHours` | number | No | `24` | Hours after purchase to allow refund |
| `tags` | string[] | No | `[]` | Arbitrary tags for filtering |
| `sortOrder` | number | No | `0` | Display sort order |
| `releasedAt` | number | No | `null` | Release timestamp (ms since epoch) |
| `expiresAt` | number | No | `null` | Expiry timestamp (ms since epoch) |

## Sale Fields

Sales are separate objects that reference items or collections by ID. Items don't need modification to go on sale, and multiple sales can be scheduled in advance.

| Field | Type | Required | Description |
|---|---|---|---|
| `saleId` | string | Yes | Unique identifier for the sale |
| `targetId` | string | Yes | `itemId` (when targeting items) or `collectionId` (when targeting collections) |
| `targetType` | enum | No | `item` (default) or `collection` |
| `discountType` | enum | Yes | `percentage` or `fixed_price` |
| `discountValue` | number | Yes | Percentage (0–100) when `discountType` is `percentage` |
| `discountPrice` | object | No | Override price `{ type, value }` when `discountType` is `fixed_price` |
| `regions` | string[] | No | Region codes; empty = all regions |
| `startsAt` | number | Yes | Start timestamp (ms since epoch) |
| `endsAt` | number | Yes | End timestamp (ms since epoch) |
| `active` | boolean | Yes | Whether the sale is active |
| `itemFilter` | object | No | Only for collection sales. Narrows which items the sale applies to: `{ tags?: string[], itemIds?: string[] }` |

When `targetType` is `collection`, the sale applies to all items in the collection by default. Use `itemFilter` to narrow it, for example, `{ "tags": ["premium"] }` only discounts items whose override entry has the `"premium"` tag. Items without overrides (or without matching tags) are unaffected by filtered sales.

## Price Structure

```json
{ "type": "game_currency", "value": "100", "currencyId": "coins" }
```

| Price Type | Description |
|---|---|
| `game_currency` | One of your game's own currencies. `value` is a whole amount and `currencyId` names a currency declared in `rundot/currencies.config.json`. |
| `direct_purchase` | Real money, charged through the player's app store. `value` is a **platform price-tier id**. |
| `bucks` | **Deprecated.** RUN Bits, the platform hard currency. `value` is the amount. Existing items keep working; use `game_currency` for new items. |

### Selling for a game currency

```json
{ "itemId": "red_hat", "name": "Red Hat", "active": true,
  "price": { "type": "game_currency", "value": "250", "currencyId": "coins" },
  "entitlements": [{ "entitlementId": "red_hat", "quantity": 1, "consumable": false }] }
```

The purchase debits the currency and grants the entitlements in one transaction, so the order is `fulfilled` or `failed`, never in between. The fulfilled order carries `currencyDebit: { currencyId, amount, balanceAfter }`, and `currency.onBalanceChanged` fires with the new balance.

When the player is short, `purchase()` rejects with `InsufficientCurrencyError` (code `insufficient_currency`) carrying `currencyId`, `deficit` and `balance`. The host opens no store: show your own pack screen, then retry. Retrying with the same idempotency key after a failed order is safe.

Orders paid in a game currency cannot be refunded with `requestRefund()`, whatever the item's `refundEligible` says.

Upload fails, naming the JSON path, when:
- a `game_currency` price names an undeclared currency, or its `value` is not a positive integer;
- an item is priced in the currency it grants;
- an item grants a premium currency and is priced in anything but `direct_purchase` (sales count: a `fixed_price` sale can change the price type);
- an item grants a `serverGrantOnly` currency;
- an item lists the same entitlement id twice, or more than 20 entitlements.

A percentage sale floors the price, so 50% off a price of 1 is 0. Purchase refuses any `game_currency` price that does not resolve to a positive integer.

A purchase is also refused before anything is charged when the item grants a currency that this kind of payment may not grant: a premium currency from anything but a real-money price, or a `serverGrantOnly` currency from any shop item.

### Selling for real money

Pin the item to a platform price tier. `value` is a **tier id** — not a dollar
amount, and not a store product id:

```json
{
  "itemId": "sword",
  "price": { "type": "direct_purchase", "value": "tier_499" },
  "entitlements": [
    { "entitlementId": "sword", "quantity": 1, "consumable": false }
  ]
}
```

Then deploy it the same way as any other shop item:

```bash
rundot game upload-server-config   # or: rundot deploy
```

…and point a tag at that config. That is the whole setup. The `entitlements`
array is the grant, exactly as it is for a `game_currency` item — there is no second
record to create and no admin call to make.

RUN owns the price ladder. Each rung (`tier_099`, `tier_499`, …) carries the
App Store, Play, Stripe, and Steam products for that price, and those products
are shared across games. Games cannot invent a price, because a game cannot
create an App Store product. Pin ids are listed in these docs; the full ladder
(`GET /v1/direct-purchase/tiers`) is admin-only because it contains every store
product id.

#### File-Only Configuration (Zero Dashboard Setup)

- **No Store Dashboards**: Developers do **not** configure products or SKUs on platforms like Google Play or the App Store. File configuration in `rundot/shop.config.json` is all that is necessary. RUN operates a universal platform price ladder where all store products are pre-provisioned and shared across all games.
- **Supported Storefronts**: Every standard price tier is live across **Web**, **iOS**, and **Android**, plus Steam. Web checkout is live out of the box with zero extra setup.
- **Sandbox Testing**: In Playground and preview environments, direct purchases operate in sandbox mode, allowing you to test checkout, order completion, and entitlement grants end-to-end without real charges. Checkout opens the RUN test store page outside the game: over Studio in a RUN Studio preview, or as an overlay on your local `npm run dev` page. Closing that overlay rejects with `direct-purchase-pending`, since a test charge may already have gone through. When checkout can't open (the store page never loads, another store is already open, no RevenueCat offering sells the item, a Studio preview runs in its own tab, or the `local` emulator target), `purchase()` rejects with `direct-purchase-unavailable`. If your page sets its own Content-Security-Policy, allow the store origin in `frame-src` (see [Purchases](PURCHASES.md)).

#### Standard Platform Price Ladder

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

#### Real-World Example: In-Game Currency Packs

To sell in-game currency packs directly for real money (as done in Teahouse for Leaves packs), configure consumable items pinned to the ladder rungs:

```json
{
  "items": [
    {
      "itemId": "diamonds_tier_099",
      "name": "Handful of Diamonds",
      "description": "75 Diamonds",
      "category": "consumable",
      "price": { "type": "direct_purchase", "value": "tier_099" },
      "entitlements": [
        { "entitlementId": "diamonds", "quantity": 75, "consumable": true }
      ],
      "active": true
    },
    {
      "itemId": "diamonds_tier_499",
      "name": "Small Diamond Pack",
      "description": "395 Diamonds",
      "category": "consumable",
      "price": { "type": "direct_purchase", "value": "tier_499" },
      "entitlements": [
        { "entitlementId": "diamonds", "quantity": 395, "consumable": true }
      ],
      "active": true
    }
  ]
}
```

The game client calls `RundotGameAPI.shop.getCatalog()` to display the packs and `RundotGameAPI.shop.purchase(itemId, idempotencyKey)` to trigger checkout. Once completed, the player receives the granted entitlements.

To give the currency a balance API, declare it in `rundot/currencies.config.json` (see the [Currency API](CURRENCY.md)). A shop entitlement whose id is a declared currency must be `"consumable": true` with no `durationDays`, or the upload fails.

The **checkout lease is per player per tier, across games**. Because the store
products are shared, two games must not run parallel `$4.99` checkouts for one
player. Two items in your own game on the same tier share it too. An abandoned
lease expires after 10 minutes. A cancelled checkout releases it at once, and so
does a Playground checkout that rejects with `direct-purchase-unavailable`, since
that checkout never opened.

### The order's `directPurchase` block

For a `direct_purchase` item the order does not complete in one call.
`purchase()` returns an order carrying a `directPurchase` block, the host runs
store checkout, and the order reaches `fulfilled` only after the charge is
verified server-side:

```json
{
  "directPurchase": {
    "sku": "tier_499",
    "provider": "revenuecat",
    "transactionId": "1000000123456789",
    "storePrices": [
      { "platform": "ios", "appStoreProductId": "com.run.tier.499" }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `sku` | string | The price-tier id the order is pinned to |
| `provider` | string \| null | `revenuecat` or `steam`; `null` until checkout binds one |
| `transactionId` | string \| null | Provider transaction id; `null` until checkout binds one |
| `storePrices` | array | The tier's store products, snapshotted at order create so a ladder edit mid-checkout cannot strand a paid player |

`storePrices` is written by every order created since the price-tier pin
shipped. An older order that lacks it cannot be resolved safely — the ladder may
have moved since it was created — so confirm and recover both reject it with
`direct-purchase-legacy-order` rather than guess. That is a support case, not a
client retry.

Direct purchases are unavailable on channels without purchase support, where
`purchase()` rejects with `direct-purchase-unavailable`. A player dismissing the
store sheet surfaces as `USER_CANCELLED`. In Playground, closing the store
overlay from outside the checkout is not a dismissal: it rejects with
`direct-purchase-pending` (see Sandbox Testing above).

If a previous attempt reached the store and the host cannot yet tell whether the
charge landed, `purchase()` rejects with `direct-purchase-pending` rather than
opening a second checkout. Treat it as retryable: surface "your purchase is
still being confirmed" and let the player try again shortly. It resolves itself
once the charge becomes visible (the order then completes without charging
again) or once enough time has passed to prove no charge happened.

A rate-limited purchase rejects with `RATE_LIMITED` and `retryAfterMs` (see
[Rate Limits](RATE_LIMITS.md)). Wait for that delay before offering a retry of
the same purchase. The shop's purchase velocity limit has its own
`velocity-limit` code and supplies no retry delay.

An explicit store dismissal confirms that the store did not charge for that
attempt. For a direct purchase, treat every `RATE_LIMITED`,
`direct-purchase-pending`, or unknown error as a possible charge. The SDK
reply does not tell the game which step failed. Tell the player the purchase
could still be pending. Reuse the same `idempotencyKey` for recovery. Wait for
any server-supplied `retryAfterMs` before enabling a retry.

> **Reuse the same `idempotencyKey` when you retry a direct purchase.** This is
> a correctness requirement, not an optimisation. Real money is charged against
> the order, and the host's protection against charging twice — the stored
> receipt, the bound Steam order, the reclaim of a charge that landed during a
> crash — is all keyed to the `orderId` the key produced. A fresh key on retry
> is a different order with none of that history, so the player is charged
> again. Generate the key once per *intended* purchase and hold it until the
> call resolves or definitively fails:
>
> ```typescript
> // Wrong: a new key on every attempt, so every attempt can charge.
> const retry = () => RundotGameAPI.shop.purchase('gem_pack', crypto.randomUUID())
>
> // Right: one key for the whole purchase, reused across retries.
> const idempotencyKey = crypto.randomUUID()
> const retry = () => RundotGameAPI.shop.purchase('gem_pack', idempotencyKey)
> ```
>
> If the error supplies `retryAfterMs`, enable the retry action after that
> delay. Call `retry()` when the player selects the action.
>
> A unique (non-consumable) item is partly self-protecting: the server resumes
> its existing pending order, and the app stores reject a second purchase of
> something already owned. **Consumable direct-purchase items have neither
> safeguard** — a stable key is the only thing standing between a retry and a
> second charge.

## Entitlements

Each item must specify what the player receives on purchase:

```json
{
  "entitlementId": "speed_boost_effect",
  "quantity": 1,
  "consumable": true,
  "durationDays": 7
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `entitlementId` | string | Yes | ID of the entitlement to grant |
| `quantity` | number | Yes | How many to grant (must be > 0) |
| `consumable` | boolean | Yes | Whether this is consumed on use |
| `durationDays` | number | No | For time-bound items, how long it lasts |

## Categories

| Category | Description |
|---|---|
| `consumable` | Used up on use (e.g., potions, boosts) |
| `non_consumable` | Permanent ownership (e.g., skins, characters) |
| `time_bound` | Expires after a duration (e.g., subscriptions, passes) |

## Collections

Collections let you sell large catalogs (episodes, chapters, level packs) without listing every item in the config. A collection defines shared defaults (price, entitlement shape, refund policy) and the server trusts the client to know what items exist.

Any `(collectionId, itemId)` pair is valid. Items without an override entry use the collection's defaults. Only items that deviate from defaults need to be listed.

### Collection Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `collectionId` | string | Yes | Unique identifier for the collection |
| `price` | object | Yes | Default price `{ type, value }` for all items |
| `entitlement` | object | Yes | `{ consumable: boolean, durationDays?: number }` |
| `refundEligible` | boolean | Yes | Default refund policy |
| `refundWindowHours` | number | Yes | Default refund window |
| `items` | array | No | Item overrides: only items that deviate from defaults |

### Item Override Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `itemId` | string | Yes | The item being overridden |
| `tags` | string[] | No | Tags for sale targeting |
| `priceOverride` | object | No | Override price `{ type, value }` |
| `refundEligibleOverride` | boolean | No | Override refund eligibility |
| `refundWindowHoursOverride` | number | No | Override refund window |

### Entitlement Mapping

Collection entitlements are derived automatically: the entitlement ID is `${collectionId}_${itemId}`, quantity is 1, and `consumable`/`durationDays` come from the collection config. No per-item entitlement configuration is needed.

Non-consumable collection items are treated as unique: a player cannot purchase the same item twice.

## SDK Usage

### Get Catalog

Fetch the full storefront. Returns all items with sale-resolved prices and a `configId` for version pinning.

```typescript
const storefront = await RundotGameAPI.shop.getCatalog()

console.log('Config version:', storefront.configId)
for (const item of storefront.items) {
  const { originalPrice, finalPrice, appliedSales } = item.resolvedPrice
  console.log(`${item.name}: ${originalPrice.value} → ${finalPrice.value}`)
  if (appliedSales.length > 0) {
    console.log('  On sale:', appliedSales.map(s => s.saleId).join(', '))
  }
}
```

By default the catalog excludes inactive, expired, and unreleased items. Pass the optional boolean flags to include them, for example when building an admin or preview view:

```typescript
// Include everything, even items not yet live
const fullCatalog = await RundotGameAPI.shop.getCatalog(true, true, true)
```

| Argument | Type | Default | Description |
|---|---|---|---|
| `includeInactive` | boolean | `false` | Include items where `active` is false |
| `includeExpired` | boolean | `false` | Include items past their `expiresAt` |
| `includeUnreleased` | boolean | `false` | Include items whose `releasedAt` is in the future |

### Get Item Detail

Fetch a single item by ID with its resolved price.

```typescript
const item = await RundotGameAPI.shop.getItemDetail('speed_boost')

console.log(item.name, item.description)
console.log('Price:', item.resolvedPrice.finalPrice.value)
console.log('Entitlements:', item.entitlements)
```

### StorefrontResponse

```typescript
interface StorefrontResponse {
  configId: string        // Server config version ID
  items: StorefrontItem[]
  collections?: StorefrontCollection[]
}
```

### Resolve Collection Item Price

The storefront includes collection info with pre-resolved pricing. Use `resolveCollectionItemPrice` to look up the price for any item in a collection locally, with no server round-trip needed.

This is a pure helper function, not a method on `RundotGameAPI.shop`. Import it directly from the package:

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'
import { resolveCollectionItemPrice } from '@series-inc/rundot-game-sdk'

const storefront = await RundotGameAPI.shop.getCatalog()

// Get the price for any episode, even ones not listed in the config
const price = resolveCollectionItemPrice(storefront, 'episodes', 'ep-42')
if (price) {
  console.log(`Price: ${price.finalPrice.value}`) // Uses collection defaults
}

// Override items get their own resolved price
const premiumPrice = resolveCollectionItemPrice(storefront, 'episodes', 'ep-premium-1')
if (premiumPrice) {
  console.log(`Premium price: ${premiumPrice.finalPrice.value}`) // Uses override price
}
```

It takes the storefront response plus a `(collectionId, itemId)` pair and returns the item's resolved price (the override's `resolvedPrice` if the item has one, otherwise the collection's `resolvedDefaults`). It returns `null` if the collection is not in the storefront.

| Argument | Type | Description |
|---|---|---|
| `storefront` | `StorefrontResponse` | The response from `getCatalog()` |
| `collectionId` | string | The collection to look in |
| `itemId` | string | The item within the collection |

Returns `StorefrontCollection['resolvedDefaults'] | null`.

### Purchase Collection Item

Buy an item from a collection. Like regular purchases, pass an `idempotencyKey` to prevent duplicates.

```typescript
const idempotencyKey = crypto.randomUUID()
const result = await RundotGameAPI.shop.purchaseCollectionItem('episodes', 'ep-42', idempotencyKey)

if (!result.success) return // player dismissed the top-up paywall

console.log('Order:', result.order.orderId)
console.log('Status:', result.order.status) // 'fulfilled'
console.log('Collection:', result.order.collectionId) // 'episodes'
```

### Purchase

Buy an item. Pass an `idempotencyKey` (for example `crypto.randomUUID()`) to prevent duplicate charges on retry — generate it once per intended purchase and reuse that same value on every retry. For `direct_purchase` items this is [a hard requirement](#price-structure).

```typescript
const idempotencyKey = crypto.randomUUID()
const result = await RundotGameAPI.shop.purchase('speed_boost', idempotencyKey)

if (!result.success) {
  // The player closed the top-up paywall. Nothing was charged and no order
  // exists. Don't show error copy — just return to the store.
  return
}

console.log('Order:', result.order.orderId)
console.log('Status:', result.order.status) // 'fulfilled'
console.log('Paid:', result.order.finalPrice.value)
```

**Always check `success` before granting.** `purchase()` resolves with one of two shapes:

| `success` | `cancelled` | `order` | Meaning |
| --- | --- | --- | --- |
| `true` | absent | `ShopOrder` | Purchase completed. Grant the item. |
| `false` | `true` | `null` | The player dismissed the top-up paywall. Nothing charged, no order. |

An item priced in a game currency never opens a store: see [Selling for a game currency](#selling-for-a-game-currency).

**Deprecated: RUN Bits (`bucks`) items.** On RUN app web and native hosts, insufficient RUN Bits opens the RUN Bits store. After a completed top-up, the host retries the original order once with the same idempotency key. Dismissing the top-up **resolves** with `{ success: false, cancelled: true, order: null }` — a closed paywall is a player choice, not a failure, so it does not reject and should not surface error copy. A completed top-up that still does not cover the order rejects with `insufficient_funds`. The Playground HTTP host instead surfaces `insufficient_funds` directly so you can fund the test wallet with the deprecated `RundotGameAPI.iap.openStore()`. New items should use a `game_currency` price; see [Purchases: Deprecated: RUN Bits](PURCHASES.md#deprecated-run-bits).

Rejections are reserved for genuine failures: stale catalog, `insufficient_currency`, still-insufficient funds after a top-up, and network/transport errors. If you are on an SDK older than the version that introduced the resolved cancel result, a dismissed paywall instead rejects with a `RundotApiError` whose code is `USER_CANCELLED` — rebuild your game against the current SDK to get the resolved shape.

If the catalog has been updated since the player last fetched it, the SDK throws a stale catalog error: re-fetch the catalog and retry.

### Get Order

Retrieve a specific order by ID.

```typescript
const result = await RundotGameAPI.shop.getOrder(orderId)
const order = result.order

console.log('Status:', order.status)
for (const entry of order.statusHistory) {
  console.log(`  ${entry.status} @ ${entry.timestamp}`)
}
```

### Get Order History

Retrieve recent orders for the current game.

```typescript
const result = await RundotGameAPI.shop.getOrderHistory({ limit: 10 })
for (const order of result.orders) {
  console.log(`${order.orderId}: ${order.itemId} - ${order.status}`)
}
```

### Request Refund

Refund a recent purchase. The player gets their currency back and the entitlements are removed.

{% hint style="info" %}
`shop.requestRefund()` applies only to items purchased with RUN Bits (`bucks`, deprecated). Orders paid in a game currency cannot be refunded. Direct real-money purchases are refunded through the storefront where the transaction occurred (e.g. Apple App Store, Google Play).
{% endhint %}

```typescript
const result = await RundotGameAPI.shop.requestRefund(orderId, 'changed_mind')

console.log('Status:', result.order.status) // 'refunded'
console.log('Refund amount:', result.order.refund.amount.value)
```

**Refund reason codes:** `changed_mind`, `accidental_purchase`, `not_as_expected`, `technical_issue`, `other`

**Refund constraints:**
- The item must have `refundEligible: true` in the config
- The request must be within `refundWindowHours` of the purchase
- Consumable entitlements must not have been used (quantity must equal what was originally granted)
- Non-refundable items (e.g., `refundEligible: false`) are always rejected

## Client-Side Analytics Events

The platform automatically tracks server-side analytics for purchases (`shop_purchase`), failed purchases (`shop_purchase_failed`), and refunds (`shop_refund`).

For client-side shop analytics, send the following events via `RundotGameAPI.analytics.logEvent()`:

| Event | When to Fire | Properties |
|---|---|---|
| `shop_item_viewed` | Player views an item detail page | `item_id`, `item_name`, `item_category`, `price` |
| `shop_item_click_purchase` | Player taps the purchase button | `item_id`, `item_name`, `price` |
| `shop_item_cancel_purchase` | Player cancels/dismisses the purchase confirmation | `item_id`, `item_name`, `price` |
| `shop_item_view_duration` | Player leaves an item detail page | `item_id`, `duration_ms` |

```typescript
// Example: track item viewed
RundotGameAPI.analytics.logEvent('shop_item_viewed', {
  item_id: item.itemId,
  item_name: item.name,
  item_category: item.category,
  price: item.resolvedPrice.finalPrice.value,
})
```

## Type Reference

### StorefrontItem

```typescript
interface StorefrontItem {
  itemId: string
  name: string
  description: string
  assets: { thumbnail?: string; banner?: string; icon?: string }
  price: { type: string; value: string }
  category: string
  unique: boolean
  active: boolean
  regions: string[]
  tags: string[]
  sortOrder: number
  releasedAt: number | null
  expiresAt: number | null
  entitlements: { entitlementId: string; quantity: number; consumable: boolean; durationDays?: number }[]
  refundEligible: boolean
  refundWindowHours: number
  resolvedPrice: {
    originalPrice: { type: string; value: string }
    finalPrice: { type: string; value: string }
    appliedSales: {
      saleId: string
      discountType: string
      discountValue: number
      discountPrice?: { type: string; value: string }
    }[]
  }
  // Present only on real-money items. Resolved from the FINAL price, so a
  // fixed_price sale that retargets another rung shows that rung's numbers.
  directPurchase?: {
    tierId: string
    nominalUsd: number | null
    displayPrice?: string
  }
}
```

- **`directPurchase`**: use `displayPrice` when the store supplies a localized
  string, and `nominalUsd` as the fallback. An item whose pin names no tier is
  omitted from the storefront entirely, so anything you receive is buyable.
- Percentage sales cannot apply to a `direct_purchase` price — there is no
  number to discount. Use a `fixed_price` sale whose `discountPrice` names a
  cheaper `tierId`.

### StorefrontCollection

```typescript
interface StorefrontCollection {
  collectionId: string
  price: { type: string; value: string }
  entitlement: { consumable: boolean; durationDays?: number }
  refundEligible: boolean
  refundWindowHours: number
  resolvedDefaults: {
    originalPrice: { type: string; value: string }
    finalPrice: { type: string; value: string }
    appliedSales: { saleId: string; discountType: string; discountValue: number; discountPrice?: { type: string; value: string } }[]
  }
  items: {
    itemId: string
    resolvedPrice: {
      originalPrice: { type: string; value: string }
      finalPrice: { type: string; value: string }
      appliedSales: { saleId: string; discountType: string; discountValue: number; discountPrice?: { type: string; value: string } }[]
    }
  }[]
}
```

- **`resolvedDefaults`**: the collection's default price with any collection-wide sales applied. Use this for items without overrides.
- **`items`**: only items with overrides are listed, each with its own `resolvedPrice`. The element type is the named, importable `StorefrontCollectionItem` (`{ itemId, resolvedPrice }`).

### ShopPrice

```typescript
interface ShopPrice {
  type: string        // 'game_currency' | 'direct_purchase' | 'bucks'
  value: string
  currencyId?: string // set for 'game_currency'
}
```

### ShopOrder

```typescript
interface ShopOrder {
  orderId: string
  userId: string
  gameId: string
  configId: string
  collectionId?: string | null  // Set for collection purchases
  itemId: string
  itemSnapshot: {
    name: string
    price: { type: string; value: string }
    entitlements: { entitlementId: string; quantity: number; consumable: boolean; durationDays?: number }[]
  }
  originalPrice: ShopPrice
  finalPrice: ShopPrice
  appliedSales: {
    saleId: string
    discountType: string
    discountValue: number
    discountPrice?: ShopPrice
  }[]
  // Present only on a fulfilled game_currency order.
  currencyDebit?: { currencyId: string; amount: number; balanceAfter: number }
  // Present only on real-money orders. See Price Structure above.
  directPurchase?: {
    sku: string                            // the pinned price-tier id
    provider: 'revenuecat' | 'steam' | null
    transactionId: string | null
    storePrices?: {
      platform: 'web' | 'ios' | 'android' | 'steam' | 'telegram'
      appStoreProductId?: string
      playProductId?: string
      stripePriceIds?: Record<string, string>
      displayPrice?: string
    }[]
  }
  status: string
  statusHistory: { status: string; timestamp: string; reason?: string }[]
  refund: null | {
    amount: { type: string; value: string }
    reasonCode: string
    requestedAt: string
    processedAt: string
  }
  idempotencyKey: string
  createdAt: string
  updatedAt: string
}
```

### ShopPurchaseResponse

The return type of `getOrder()` and `requestRefund()`, and the success arm of `ShopPurchaseResult`. The order is always present.

```typescript
interface ShopPurchaseResponse {
  success: true
  cancelled?: false
  order: ShopOrder
}
```

### ShopPurchaseResult

What `purchase()` and `purchaseCollectionItem()` resolve to. Narrow on `success` (or `cancelled`) before touching `order` — TypeScript will not let you read `order.orderId` until you do.

```typescript
interface ShopPurchaseCancelledResponse {
  success: false
  cancelled: true
  order: null
}

type ShopPurchaseResult = ShopPurchaseResponse | ShopPurchaseCancelledResponse
```

### ShopOrderHistoryResponse

The return type of `getOrderHistory()`. The orders live under `orders`; `success` reports whether the lookup succeeded.

```typescript
interface ShopOrderHistoryResponse {
  success: boolean
  orders: ShopOrder[]
}
```

The `telegram` store value is reserved. The Telegram Mini App and Stars adapter
were removed before launch. RUN does not provide Telegram checkout.
