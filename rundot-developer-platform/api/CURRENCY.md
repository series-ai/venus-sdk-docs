# Currency API (BETA)

Give your game its own currencies: coins the game hands out, gems the player buys. A currency is a consumable [entitlement](ENTITLEMENTS.md) with a declaration, so balances live on the server and every change is recorded.

## Declare your currencies

Add `rundot/currencies.config.json`. Each key is the currency id, which is also its entitlement id.

```json
{
  "coins": { "displayName": "Coins", "icon": "assets/currencies/coins.png", "maxBalance": 100000 },
  "gems":  { "displayName": "Gems",  "icon": "assets/currencies/gems.png",  "premium": true }
}
```

| Field | Default | Meaning |
|---|---|---|
| `displayName` | required | Shown to players. Never used to address the currency. |
| `icon` | none | Image in your built bundle. See [Icons](#icons). |
| `maxBalance` | none | Cap on game grants. A grant past it is refused. Real-money purchases are always fulfilled. |
| `premium` | `false` | Real-money shop purchases mint it, and [reward rules](REWARDS.md) can give it away. `currency.grant` cannot grant it. |
| `serverGrantOnly` | `false` | Free currencies only. Only multiplayer room code and the server-checked [reward rules](REWARDS.md) (`calendar`, `daily`, `gift`) can grant it; the game client and the shop cannot. |

A currency id starts with a lowercase letter and uses only lowercase letters, digits and `_`, at most 40 characters. Unknown fields are rejected, so a misspelt flag fails the upload instead of quietly defaulting to `false`.

`premium` and `serverGrantOnly` are fixed for a game once uploaded. You cannot change them or reuse the id for the other kind. An id that players already hold can become a free currency, but not a premium one; pick a fresh id for a premium currency.

The file uploads with the rest of your server config (`rundot deploy`, `rundot game upload-server-config`, or a Studio deploy). The upload fails, naming the JSON path, when:

- a declaration is malformed, or sets `serverGrantOnly` on a premium currency;
- `icon` breaks the path rules in [Icons](#icons);
- a shop item grants a currency without `"consumable": true`, or with a `durationDays`;
- a shop collection's generated entitlement ids (`<collectionId>_<itemId>`) could equal a currency id;
- a collectible rule grants a premium or `serverGrantOnly` currency;
- a currency's `premium` or `serverGrantOnly` differs from what the game registered.

## Use it

```typescript
const coins = await RundotGameAPI.currency.getBalance('coins')

const unsubscribe = RundotGameAPI.currency.onBalanceChanged(({ currencyId, balance }) => {
  updateHud(currencyId, balance)
})

await RundotGameAPI.currency.grant('coins', 50, `level-${levelId}-clear`)
await RundotGameAPI.currency.spend('coins', 10, `hint-${hintId}`)
```

| Method | Returns |
|---|---|
| `getBalance(currencyId)` | `Promise<number>`. A currency the player never held reads as 0. |
| `spend(currencyId, amount, idempotencyKey)` | `Promise<{ currencyId, balance }>` |
| `grant(currencyId, amount, idempotencyKey)` | `Promise<{ currencyId, balance }>` |
| `onBalanceChanged(listener)` | An unsubscribe function |

- `amount` is a positive integer.
- `idempotencyKey` makes retries safe: the same key never applies twice. Build it from the event (`level-12-clear`), not from a random value per call.
- Grant at checkpoints such as the end of a level, not per pickup. Grants are rate-limited.
- `onBalanceChanged` fires only for currencies: after `currency.grant`, `currency.spend`, `rewards.claim` and shop purchases priced in a currency, made in this session. Consuming a currency through the plain `entitlements` API does not fire it; use `currency.spend`. It does not fire for room grants or changes on another device; call `getBalance` when you need to be sure.
- To charge for shop items, price them in the currency. See [Shop API](SHOP.md).
- To give currency away by a rule (a login calendar, a daily stipend, achievement tiers, a payout per quest), premium included, declare it in `rundot/rewards.config.json`. See [Rewards API](REWARDS.md).

### Errors

Failures reject with a `RundotApiError`. Check `error.code`:

| Code | When |
|---|---|
| `insufficient_currency` | `spend`, or `shop.purchase` of an item priced in the currency, with too little balance. The error is an `InsufficientCurrencyError` with `currencyId`, `deficit` and `balance` (`deficit` and `balance` are `null` if the balance could not be read). |
| `currency_undeclared` | The id is not in `currencies.config.json`. |
| `currency_premium` | `grant` on a premium currency. Give it away with [rewards](REWARDS.md) instead. |
| `currency_server_grant_only` | `grant` on a `serverGrantOnly` currency. |
| `currency_max_balance` | The grant would pass `maxBalance`. Nothing is granted. |
| `rate_limited` | Too many grants. Retry later. |

`grant` and the balance event need a recent RUN.world app. On older app versions `grant` fails and the event never fires.

## Icons

Only your game renders the icon. The platform does not host or show it.

- A path relative to the root of your built bundle, such as `assets/currencies/coins.png`. No absolute URLs, leading `/`, `..` or backslashes.
- PNG or WebP, square, 256×256, transparent background, no text in the image. At most 64 KB.
- The CLI warns, but does not fail, when the file is missing from your build output, is not PNG or WebP, is not 256×256, or is over 64 KB. The path rules above are enforced at upload.

## Free currencies can be forged

The player controls the game client, so anything the client can grant, a player can grant themselves. That is fine for a free currency that only changes their own game.

Do not rank, trade or pay out on a client-grantable currency. For anything that carries value between players (match rewards, leaderboard stakes, trades), mark it `serverGrantOnly` and grant it from room code with [`this.services.currency.grant`](MULTIPLAYER.md#currency-grants), or make it `premium`.

[Reward rules](REWARDS.md) bound what a player can collect: the server pays them, and the upload prints the most each currency can pay one player.

## Testing locally

In mock mode the entitlement, shop and currency APIs share one balance, so grants, spends and shop purchases move what `getBalance` returns. The mock reads your declaration from `rundot/currencies.config.json` (or call [`setMockData`](LIVEOPS.md#mock-mode-no-backend-no-sign-in) with your own `currencies`) and enforces the same rules and error codes as production.
