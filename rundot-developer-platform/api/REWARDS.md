# Rewards API (BETA)

Give currency away on a schedule the server enforces: a login calendar, a daily stipend, a one-time gift, achievement tiers, or a payout per quest. Rewards can pay any [game currency](CURRENCY.md), premium included, without letting players create it.

You declare each rule in `rundot/rewards.config.json`. The game asks to claim a reward; the server checks the rule and the player's progress, and decides the amount. The game never says how much.

Use rewards instead of `currency.grant` whenever a payout follows a rule. `currency.grant` cannot pay a premium currency, and anything the client grants, a player can grant themselves.

## Declare your rewards

Add `rundot/rewards.config.json` beside `rundot/currencies.config.json`. Each key is a reward id. Each rule has a `kind` and pays a grant: a map of declared currency id to a positive whole amount.

```json
{
  "$schema": "../node_modules/@series-inc/rundot-game-sdk/schemas/rewards.config.json",
  "login": {
    "kind": "calendar",
    "days": [{ "coins": 100 }, { "coins": 150 }, { "gems": 5 }, { "coins": 200 }, { "coins": 250 }, { "coins": 300 }, { "gems": 20 }],
    "missedDay": "continue",
    "afterLastDay": "repeat"
  },
  "daily_coins": { "kind": "daily", "grant": { "coins": 50 } },
  "launch_gift": { "kind": "gift", "grant": { "gems": 50 }, "until": "2027-02-01" },
  "achievements": {
    "kind": "milestones",
    "milestones": {
      "ships_10": { "gems": 5 },
      "ships_100": { "gems": 10 },
      "ships_1000": { "gems": 25, "coins": 1000 }
    }
  },
  "quest_reward": { "kind": "repeatable", "grant": { "gems": 5 }, "perDay": 5 }
}
```

In these examples `coins` is a free currency and `gems` a premium one, both declared in `rundot/currencies.config.json`.

`$schema` points your editor at the JSON Schema shipped in the SDK package, so it autocompletes kinds and fields and flags mistakes as you type. The upload ignores it, and any other key starting with `$`.

The SDK playground, Studio preview, `rundot deploy` and `rundot game upload-server-config` upload the file with the rest of your server config. The server validates it on upload. Update an older `rundot` CLI first: it skips the file. A Studio deploy uploads it once Studio's built-in CLI is updated.

### Ids and limits

| What | Rule |
|---|---|
| Reward id | Starts with a lowercase letter; lowercase letters, digits and `_`; at most 40 characters. `rewards`, `__proto__`, `constructor` and `prototype` are reserved. |
| Milestone id, repeatable entry id | Letters, digits, `_` and `-`; 1 to 128 characters. `__proto__`, `constructor` and `prototype` are reserved for milestone ids. |
| Rules per game | 50 |
| Currencies in one grant | 5 |
| Calendar days | 1 to 60 |
| Milestones in one rule | 1 to 500 |
| `perDay` | 1 to 50 |
| Whole file | 256 KiB of JSON |

### Every kind

| `kind` | Pays | Most per accounting day | Most per player, ever |
|---|---|---|---|
| `calendar` | The next day's grant, once per accounting day | The largest day | The sum of `days` for `continue` + `stop`; otherwise no limit |
| `daily` | `grant`, once per accounting day | `grant` | No limit |
| `gift` | `grant`, once per player, until `until` | `grant` | `grant` |
| `milestones` | A milestone's grant, once per milestone id | All milestones | All milestones |
| `repeatable` | `grant` for each new entry id, up to `perDay` a day | `grant` × `perDay` | No limit |

An accounting day is the player's local date. See [Accounting days](#accounting-days).

Every kind also takes an optional window:

- `from`: when the rule opens. `until`: when it closes (exclusive).
- Each is a date (`2027-01-15`, the start of that day in UTC) or an ISO 8601 timestamp with an offset (`2027-01-15T09:00:00-08:00`). Dates are from the year 2000 on.
- Outside the window a claim fails with `reward_closed`. A date means midnight UTC, not the player's local midnight; use a timestamp with an offset when the local time matters.

## Claim

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const rewards = await RundotGameAPI.rewards.list()

const result = await RundotGameAPI.rewards.claim('login')
// { rewardId: 'login', kind: 'calendar', dayKey: '2027-01-15', day: 3,
//   granted: { gems: 5 }, balances: { gems: 105 }, nextClaimAt: 1800057600000 }

await RundotGameAPI.rewards.claim('achievements', 'ships_100')
await RundotGameAPI.rewards.claim('quest_reward', `quest-${questId}`)
```

| Method | Returns |
|---|---|
| `list()` | `Promise<RewardStatus[]>`: every rule in the config with this player's progress. See [Status](#status). |
| `claim(rewardId, entryId?)` | `Promise<RewardClaimResult>`. Rejects with a `RewardError`. See [Errors](#errors). |

- `calendar`, `daily` and `gift` take no `entryId`. They pay at most once per accounting day (a gift, once ever), so a retry or a second tap fails with `reward_not_ready` (calendar, daily) or `reward_already_claimed` (gift) and pays nothing.
- `milestones` takes the milestone id. `repeatable` takes an entry id the game builds from the event, such as `quest-${questId}` or `ad-${placement}-${runId}`. The same entry id pays once per accounting day; on a later day it is a new event.
- A claim fires `currency.onBalanceChanged` for each currency it paid.

### One example per kind

Each example is a complete `rundot/rewards.config.json`.

**`calendar`**: a 7-day login calendar. Claim once a day; the server pays the next day in the list.

```json
{
  "$schema": "../node_modules/@series-inc/rundot-game-sdk/schemas/rewards.config.json",
  "login": {
    "kind": "calendar",
    "days": [{}, { "gems": 5 }, {}, { "gems": 10 }, {}, { "gems": 20 }, { "gems": 50 }],
    "missedDay": "continue",
    "afterLastDay": "repeat"
  }
}
```

```typescript
const result = await RundotGameAPI.rewards.claim('login')
showToast(`Day ${result.day}`)
```

| Field | Values |
|---|---|
| `days` | One grant per day, in order. `{}` is a day that pays nothing; claiming it still uses the day. |
| `missedDay` | `continue`: a missed day doesn't matter; the next claim pays the next day in the list. `restart`: a missed accounting day sends the player back to day 1. |
| `afterLastDay` | `repeat`: start again at day 1. `stop`: the calendar is finished for that player, for good. |

Both fields are required, so you always choose the behaviour. A `restart` calendar can pay day 1 again after any gap, so it has no lifetime limit even with `stop`.

**`daily`**: the same grant once per accounting day.

```json
{
  "$schema": "../node_modules/@series-inc/rundot-game-sdk/schemas/rewards.config.json",
  "daily_coins": { "kind": "daily", "grant": { "coins": 50 } }
}
```

```typescript
await RundotGameAPI.rewards.claim('daily_coins')
```

**`gift`**: a grant each player can claim once, until `until` (required). Good for an apology or a launch gift.

```json
{
  "$schema": "../node_modules/@series-inc/rundot-game-sdk/schemas/rewards.config.json",
  "sorry_jan_15": { "kind": "gift", "grant": { "gems": 50 }, "from": "2027-01-15", "until": "2027-01-22" }
}
```

```typescript
await RundotGameAPI.rewards.claim('sorry_jan_15')
```

**`milestones`**: a grant per milestone, once each. The game says when a milestone is reached.

```json
{
  "$schema": "../node_modules/@series-inc/rundot-game-sdk/schemas/rewards.config.json",
  "achievements": {
    "kind": "milestones",
    "milestones": {
      "ships_10": { "gems": 5 },
      "ships_100": { "gems": 10 },
      "crates_red_100": { "gems": 5, "coins": 500 }
    }
  }
}
```

```typescript
if (shipsBuilt >= 100) {
  await RundotGameAPI.rewards.claim('achievements', 'ships_100')
}
```

**`repeatable`**: a grant per event, up to `perDay` events per accounting day. The game says when the event happened.

```json
{
  "$schema": "../node_modules/@series-inc/rundot-game-sdk/schemas/rewards.config.json",
  "quest_reward": { "kind": "repeatable", "grant": { "gems": 5 }, "perDay": 5 }
}
```

```typescript
await RundotGameAPI.rewards.claim('quest_reward', `quest-${questId}`)
```

## Which kinds can pay which currencies

| Kind | Who decides the event happened | Free | `serverGrantOnly` | Premium |
|---|---|---|---|---|
| `calendar`, `daily`, `gift` | The server, from its clock and the window | Yes | Yes | Yes |
| `milestones`, `repeatable` | The game | Yes | No: upload rejects it | Yes |

`milestones` and `repeatable` pay on the game's word. A cheater who controls the client can claim them without doing the thing:

- `milestones`: every milestone at once, so up to the sum of the rule.
- `repeatable`: `perDay` claims every accounting day.

They can never get more than that. Size these rules so that claiming them early is acceptable. The upload output names every such rule.

## Accounting days

Every rule counts in accounting days: the player's local date.

- The host sends the device's time zone with each `list()` and `claim()`. The server keeps one zone per player for each rule, and accepts a change of zone at most once every 7 days. Until then it keeps counting in the zone it has.
- A first claim with no zone, or a zone the server does not recognise, counts in UTC.
- Accounting days never go backwards. Moving the device east to claim early moves the player's day ahead, and the player then waits for the real date to catch up. Moving west cannot reopen a day already used.
- Daylight-saving changes don't skip or repeat a day.
- "Once a day" means once per accounting day, not once per 24 hours. A player can claim at 23:59 and again at 00:01, so any rolling 24 hours can span two accounting days and pay twice.

Don't work out the day yourself. Read `claimable` and `nextClaimAt` from `list()`, and show countdowns from `nextClaimAt`.

## Status

`list()` returns one `RewardStatus` per rule. Every status has:

| Field | Meaning |
|---|---|
| `rewardId`, `kind` | The rule. |
| `dayKey` | Today's accounting day for this player (`YYYY-MM-DD`). |
| `timezone` | The zone the server counts this rule in. |
| `open` | Inside `from`/`until`. |
| `requiresMet` | `false` only for a rule with [`requires`](#coming-requires) that the player does not meet. |
| `claimable` | The rule would pay now. For `milestones` and `repeatable`, a new milestone id or entry id would pay. It ignores `maxBalance`: when the payout would take a currency past it, `claimable` is still `true` and the claim fails with [`currency_max_balance`](#errors). |
| `blockedBy` | What keeps the rule shut regardless of progress: `'closed'` (outside the window), `'requires'`, `'test_tag'` (a test release; see [Test releases](#test-releases)), or `null`. |
| `nextClaimAt` | Epoch ms when a claim will next pay, inside the window. `null` when claimable now, or when no time is known (finished, already claimed, or blocked by `requires` or `test_tag`). |

And by kind:

| `kind` | Fields |
|---|---|
| `calendar` | `day`: the 1-based day the next claim pays (the last day once finished). `days`: how many days the list has. `next`: that day's grant (`{}` once finished). `finished`: a `stop` calendar has nothing left. |
| `daily` | `grant` |
| `gift` | `grant`, `claimed`, `until` (epoch ms) |
| `milestones` | `claimed`: milestone ids already paid. `remaining`: milestone id to grant, for the ones not paid yet. |
| `repeatable` | `grant`, `claimedToday`, `perDay` |

```typescript
import type { RewardStatus } from '@series-inc/rundot-game-sdk'

function describeLogin(status: RewardStatus): string {
  if (status.kind !== 'calendar') return ''
  if (status.finished) return 'All days claimed'
  if (status.claimable) return `Claim day ${status.day}`
  if (status.nextClaimAt === null) return ''
  return `Next reward in ${formatCountdown(status.nextClaimAt - Date.now())}`
}
```

## Claim result

| Field | Meaning |
|---|---|
| `rewardId`, `kind` | The rule. |
| `dayKey` | The accounting day the claim counted on. |
| `day` | Calendar only: the 1-based day paid. |
| `entryId` | Milestones and repeatable: the id you sent. |
| `granted` | What this claim paid. Empty for a calendar day declared as `{}`. |
| `balances` | The new balance of each currency paid. |
| `nextClaimAt` | Epoch ms when this rule next pays, inside the window, or `null`. Calendar and daily: the start of the next accounting day (`null` once a `stop` calendar finishes). Repeatable: the next accounting day once `perDay` is used; `null` while more entry ids can pay today. Gift and milestones: `null`. |

## Errors

`claim()` rejects with a `RewardError`, a `RundotApiError` with three extra fields, each `null` when absent: `nextClaimAt`, `currencyId` and `requires`. Check `error.code`; `RewardErrorCode` has the constants.

| Code | When | What to do |
|---|---|---|
| `rewards_unavailable` | This app version or server cannot pay rewards. `list()` rejects with it too. | Hide the feature. |
| `reward_unknown` | The reward id is not in the live config, or the milestone id is not in the rule. Also what a removed rule returns. | Hide the reward. |
| `reward_not_ready` | Calendar or daily already claimed this accounting day. A repeatable rule also sends it when the player's accounting day is behind their last claim after a zone change. | Wait for `error.nextClaimAt`. |
| `reward_already_claimed` | The gift, this milestone, or this repeatable entry id today was already paid. | Treat it as done. |
| `reward_finished` | A `stop` calendar has nothing left. | Show it as complete. |
| `reward_daily_limit` | A repeatable rule reached `perDay` today. | Wait for `error.nextClaimAt`. |
| `reward_closed` | Outside `from`/`until`. | Hide the reward. `error.nextClaimAt` is set when it opens later. |
| `reward_requires` | The player does not meet `requires`. `error.requires` names it. | Not reachable yet; see [Coming: `requires`](#coming-requires). |
| `reward_requires_unavailable` | Mock only: the rule uses `requires`, which upload rejects today. | Remove `requires`. |
| `reward_entry_required` | `milestones` or `repeatable` claimed without an `entryId`. | Fix the call. |
| `invalid_argument` | A malformed `entryId`, or an `entryId` on a calendar, daily or gift claim. | Fix the call. |
| `currency_max_balance` | Paying would take `error.currencyId` past its `maxBalance`. Nothing is paid and the claim stays open. | Ask the player to spend some first, then claim again. |
| `currency_premium`, `currency_server_grant_only` | A test release, and the player is not the game's owner or an editor. The mock also sends `currency_server_grant_only` for a `milestones` or `repeatable` rule that pays a `serverGrantOnly` currency, which upload rejects. | Test as the owner, or on the `public` release. |
| `currency_undeclared` | Mock only: the rule pays a currency not in `currencies.config.json`, which upload rejects. | Declare the currency. |
| `game_session_required` | The host could not get a game session, even after one retry. | Try again later. |
| `rate_limited` | More than 30 claims a minute from one player. | Try again after `error.retryAfterMs`. |

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'
import { RewardError, RewardErrorCode } from '@series-inc/rundot-game-sdk'

async function claimLogin(): Promise<void> {
  try {
    const result = await RundotGameAPI.rewards.claim('login')
    showReward(result.granted)
  } catch (error) {
    if (!(error instanceof RewardError)) return showClaimFailed()
    if (error.code === RewardErrorCode.UNAVAILABLE) hideLoginCalendar()
    else if (error.nextClaimAt !== null) showCountdown(error.nextClaimAt)
    else showClaimFailed()
  }
}
```

### Older app versions

Rewards need a recent RUN.world app and server. On an older app version, `list()` and `claim()` reject with `rewards_unavailable`. Call `list()` before showing a rewards feature, and hide the feature when it rejects with that code. Don't fall back to `currency.grant`: it cannot pay a premium currency, and the client decides what it grants.

## What upload checks

The upload fails, naming the JSON path, when:

- a rule doesn't match the schema: an unknown `kind` or field, a missing field, a bad id, or a limit from [Ids and limits](#ids-and-limits);
- a grant names a currency not declared in `rundot/currencies.config.json`, or an amount that isn't a positive whole number;
- a single grant is larger than its currency's `maxBalance`, so it could never be paid;
- `from` or `until` is not a real date, or `until` is not after `from`;
- a `milestones` or `repeatable` rule pays a `serverGrantOnly` currency;
- a rule uses `requires` (not available yet);
- a reward id was uploaded before with a different `kind`;
- a total in the budget passes `Number.MAX_SAFE_INTEGER`.

When it passes, `rundot deploy` and `rundot game upload-server-config` print the most each currency can pay one player. For the first example on this page:

```
Rewards (per player)
  coins (free)
    recurring:       at most 350 a day (login 300, daily_coins 50); no lifetime limit
    one-time:        1,000 (achievements 1,000)
    most in one day: 1,350
    a cheater can claim early: achievements (milestones), 1,000
  gems (premium)
    recurring:       at most 45 a day (login 20, quest_reward 5 × 5); no lifetime limit
    one-time:        90 (launch_gift 50, achievements 40)
    most in one day: 135
    a cheater can claim early: achievements (milestones), 40; quest_reward (repeatable), within its daily limit
  "a day" is an accounting day, the player's local date. Any rolling 24 hours can span two.
```

- `recurring`: the most the rules that pay every day can pay in one accounting day.
- `one-time`: rules with a lifetime limit (gifts, milestones, `continue` + `stop` calendars).
- `most in one day`: the sum of each rule's largest single-day payout: a calendar's biggest day, a daily or gift grant, every milestone, a repeatable's `perDay` claims. No player gets more in one accounting day, though few get that much.
- `a cheater can claim early`: the `milestones` and `repeatable` rules for this currency.

These are upper bounds. `maxBalance` can only lower what a player actually gets. A Studio deploy does not show this output yet.

## Test releases

Claims on the `public` release use each player's real progress. Claims on any other release, such as `private` (the private share link and Playground), keep separate test progress that never touches the public game.

On a test release, a rule that can pay a premium or `serverGrantOnly` currency pays only the game's owner and editors. Anyone else gets `currency_premium` or `currency_server_grant_only`, and `list()` shows `blockedBy: 'test_tag'`. Rules that pay only free currencies pay anyone.

## Testing locally

In mock mode the SDK's Vite plugin loads `rundot/rewards.config.json` (or call [`setMockData`](LIVEOPS.md#mock-mode-no-backend-no-sign-in) with your own `rewards`), and the mock runs the same rules as the server on the mock economy, so claims move what `currency.getBalance` returns. It refuses what upload would reject (`requires`, undeclared currencies, `serverGrantOnly` on `milestones` or `repeatable`) at claim time. It does not check the file against the schema: a rule without a known `kind` is left out of `list()`.

Mock time can be moved forward, so a 7-day calendar plays through in seconds:

```typescript
const DAY_MS = 24 * 60 * 60 * 1000

await RundotGameAPI.rewards.claim('login')     // day 1
RundotGameAPI.rewards.advanceTime?.(DAY_MS)
await RundotGameAPI.rewards.claim('login')     // day 2
```

- `advanceTime(ms)` exists only in mock mode, so call it with `?.`. It also moves entitlement expiry.
- Mock progress lives in memory and resets when the page reloads.
- Playground calls the real server on your game's `private` release. Upload the config first (`rundot deploy` or `rundot game upload-server-config`).

## Editing rules after launch

- New amounts apply to the next claim. A claim made while you publish may pay under the config that was live when it started.
- A rule's `kind` never changes. To change it, use a new reward id.
- A removed rule's claims fail with `reward_unknown`. Its progress is kept, so adding the same id back continues where each player was.
- Finishing a `stop` calendar is permanent: adding days later does not reopen it for players who finished. Give a new allowance a new reward id.
- If you shorten a `stop` calendar, players already past the new end get `reward_finished` while the list is short, and continue at their next unpaid day if you add the days back.
- A shorter `repeat` calendar wraps to day 1.

## Moving an existing calendar or achievement track onto rewards

Server progress starts empty, so every player starts the new rules from the beginning, including rewards they already collected in the client's save.

- Give the new rules new reward ids.
- Remove the client-side payout in the same release, so nothing pays twice.
- Read the upload output to see the most a player can collect again.

## Coming: `requires`

A rule will be able to require something the player owns right now, such as a pass: `"requires": { "owns": "<entitlementId>" }`. It means "while the pass is active", not "a set number of payouts per purchase". It is not available yet: upload rejects a rule with `requires`, and the mock refuses to claim it with `reward_requires_unavailable`.
