---
icon: bullhorn
---

# Marketing Your Game

Run paid ad campaigns for your game straight from the `rundot` CLI. You write a short prompt, RUN.world generates the source ad creatives for you, and a campaign is submitted to Meta (Facebook / Instagram) or Google Ads to drive new players to your game.

{% hint style="info" %}
This is **paid user acquisition** — *spending* to bring new players to your game. To *earn* revenue by showing ads inside your game, see the [Ad Monetization API](api/ADS.md).
{% endhint %}

{% hint style="info" %}
**Meta Android and Meta web are GA.** `rundot marketing` is generally available for Meta Android and Meta web campaigns, and for Google campaigns that run on web only, without setting any flags. iOS, Google app campaigns (Android or iOS), and the `reddit`, `run`, and `unity` networks are currently in beta and require setting:

```bash
export RUNDOT_BETA_FEATURES=1
```
{% endhint %}

## How it works

You build a campaign locally, RUN.world generates the assets, and you submit it. Submitting **does not start spending money** — every campaign is reviewed by the RUN.world team and only goes live once it's approved ("flighted").

```
rundot marketing prepare   →  scaffold a campaign + write its prompt
rundot marketing generate  →  RUN.world generates source ad creatives (AI)
rundot marketing submit    →  upload + submit for review (created PAUSED)
        │
        ▼
  RUN.world review  →  approved campaigns are flighted (go live) and start spending
        │
        ▼
rundot marketing stats     →  track spend, installs, ROAS, and more
```

All commands run from your game's project directory and use the same `game.config.prod.json` as `rundot deploy`. Add `--game-id` to target a specific game.

## 1. Prepare a campaign

```bash
rundot marketing prepare --name spring-push --platforms android
```

This creates a local campaign folder under `rundot/marketing/spring-push/`:

```
rundot/marketing/spring-push/
  campaign.json          # the campaign manifest (prompts, targeting, etc.)
  logo/                  # AI-generated logo (auto-reference for style consistency)
  square/                # 1:1 source creatives (every network uses this)
  vertical/              # 9:16 source creatives (auto-generated for networks that use it, e.g. Meta)
  landscape/             # 1.91:1 source creatives (auto-generated for networks that use it, e.g. Meta, Google)
  video/                 # optional hand-uploaded video (or lead-in video for Meta playables / Unity)
  playable/              # optional playable ad bundle (0.zip on Google; 0.html on Meta/Unity)
  references/            # reference images that guide AI generation
```

Source creatives are **network-agnostic**: each ad network (Meta, Google, Reddit) adapts the same images to its own slots. Prepare a separate campaign per network when you want distinct creative per network.

Useful options:

| Option | Purpose |
| --- | --- |
| `--network meta` | Ad network to run on: `meta` (default), `google`, `reddit`, or `run` (RUN's own in-app house cross-promo network, mobile-web). `google` supports `traffic-install` campaigns, and `player-activated` and `engaged-play` campaigns on web only (they send players to your game's page); it has no `value` campaigns. Google `purchase` campaigns run only on campaigns RUN funds, so `prepare` refuses one that spends your credits; use `--goal install` on Google or `--network meta` for a purchase campaign. |
| `--platforms web,ios,android` | Which platforms to advertise on. **Required for a new campaign**: `prepare` stops and asks for it when you leave it out. The web-only `run` network uses web on its own. `ios` needs `RUNDOT_BETA_FEATURES=1`. Re-running `prepare --override` keeps the platforms you chose. |
| `--genre puzzle` | Steer creative concepts (`puzzle`, `arcade`, `idle`, `rpg`, `strategy`, `simulation`, `action`, `casual`, `card`, `platformer`). |
| `--art-style chibi` | Steer the art style toward proven lower-CPI looks (`chibi`, `pixel`, `anime`, `blocky`, `flat-cartoon`, `hand-drawn`; `painterly`/`cinematic` selectable). Defaults to a clean stylized cartoon look. |
| `--budget 500000` | Total campaign budget in credits for a fixed flight — spent over the whole flight window. 50,000–25,000,000 credits (1,000 credits = $1 USD). Omit if using `--ongoing` (default 250,000 credits). |
| `--days 14` | Length of the flight window in days (default 14, max 90) for fixed flights. Omit if using `--ongoing`. |
| `--ongoing` | Run continuously with no fixed end date until manually paused or canceled. Requires `--daily-budget`. |
| `--daily-budget 50000` | Daily budget in credits for an ongoing campaign (minimum 1,000 credits = $1/day). |
| `--countries US,BR,MX` | Target specific countries (2-letter ISO codes). Default: US. |
| `--age-min 21` / `--age-max 45` | Target an age range (13–65). Default: 18–65. |
| `--prompt-square "..."` | Override the square-creative prompt inline (also `--prompt-vertical`, `--prompt-landscape`, `--prompt-logo`). |
| `--prompt-square-file ./prompt.md` | Provide the prompt from a file. |
| `--override` | Overwrite an existing campaign of the same name. |
| `--with-playable` | Include an interactive playable ad built from your game project (Google and Meta app legs only; `web` legs and Meta `--budget-mode abo` are refused). |
| `--playable-orientation responsive` | Playable ad orientation: `responsive` (default), `portrait`, or `landscape` (Google, Meta, Unity). |
| `--creative-format playable` | Unity only: creative pack format — `video` (default, 1 square + 1 MP4), `playable` (1 HTML playable, 0 square images), or `video+playable` (1 MP4 + 1 HTML playable, 0 square images). |

### Campaign Scheduling: Fixed Flights vs. Ongoing Campaigns

You can run campaigns under two different scheduling models:

- **Fixed Flight Window (default):** Set `--budget <credits>` and `--days <n>` (e.g. `--budget 250000 --days 14`). The ad network paces your total budget across the designated flight window. `prepare` warns when that implied pace (budget ÷ days ÷ number of platform legs) is at or below ~50,000 credits/day, since that may gather too little signal during the learning phase.
- **Ongoing / Evergreen Campaigns:** Set `--ongoing --daily-budget <credits>` (e.g. `--ongoing --daily-budget 50000` for 50,000 credits = $50/day). Ongoing campaigns run continuously without an expiration date, extending daily as long as creator credits remain in your balance. To submit an ongoing campaign, confirm the interactive prompt or pass `--confirm-ongoing`.

On Meta and Google, `generate` makes a fixed default set of distinct creative concepts ("creative families") at any budget: 4 concepts (10 Meta images or 7 Google images), or 3 concepts in every ratio (9 images) for Meta placement delivery (see below).

Prompts default to built-in templates that fill in your game's name and description automatically. Edit `campaign.json` (or use the `--prompt-*` flags) to customize them.

## 2. Generate creatives

```bash
rundot marketing generate --name spring-push
```

RUN.world generates the ad images server-side, resizes them to spec, and downloads them into your campaign folder.

| Option | Purpose |
| --- | --- |
| `--kind square` | Generate only one source-creative kind (`square`, `vertical`, `landscape`, `logo`). Omit to generate `logo` **plus every image kind your chosen network uses** — e.g. all three for Meta, `square`+`landscape` for Google, `square` only for Reddit/`run`. |
| `--variants 10` | Leave this out to get the full default set. Set it only to make more: the number of concepts ("creative families") to generate, each in every ratio on Meta and Google (capped at 10 per kind). On Meta this doesn't map to separate ads — see the delivery-mode note below. |
| `--no-diversify` | Disable distinct per-variant concepts (diversification is on by default). |
| `--model <id>` | Image model to use (pick an id from `rundot generate image-models`). Omit to use the server's default model; `--regen` reuses the asset's saved model when it has one. |
| `--reference ./logo.png --reference https://…/art.png` | Reference images (local files or HTTPS URLs) to guide style. Repeatable (max 4) — pass the flag once per image; comma-separated lists are **not** supported. |
| `--regen square/0.png` | Regenerate a single asset. |
| `--new-seed` | Use a fresh random seed when regenerating. |
| `--force` | Overwrite existing assets. |

Before a paid square or landscape generation starts, the CLI preflights every reference image with OCR. Detected text produces a warning but does not block the run; use text-free references to reduce copied text. Generated output at or above the advisory threshold is still saved and flagged for review.

By default `generate` produces **distinct** concepts per variant (not N samples of one prompt). On Meta the default set is 4 square, 3 vertical, and 3 landscape images (10 in all), or 3 of each (9) for placement delivery; on Google it is 4 square and 3 landscape (7). The set stays the same at any budget, so don't cut it down for a small one. On networks that run one ad per image, `generate` warns when the budget per creative falls below ~15,000 credits a day, since those creatives may not clear the learning phase. You can add your own images or a video to the folders too. Add them to the full set rather than replacing it: `rundot marketing generate --name <name>` keeps your files and fills in the missing images.

{% hint style="info" %}
**How images actually deliver on Meta.** New Meta campaigns default to **asset-pool** delivery: every selected image across `square`/`vertical`/`landscape` ships as one pool (up to 30 images on an app-only campaign; a campaign with a web leg holds up to 10 images and videos combined) and **Meta** decides which ones actually get shown. That is expected, and per-image reporting for this mode isn't guaranteed. The legacy **placement** mode instead builds placement ads when you select at least two image kinds that the campaign can place and no video: each ad shows one image per kind, and there is one ad per image of the placeable kind you have most of, so every selected image of those kinds ships. A kind with no placement on the campaign's targeting (vertical images on desktop web) does not serve. Otherwise one ad carries every selected image and video.
{% endhint %}

## 3. Ad copy

Ad copy is **campaign-level**: you author it once in **`campaign.json`** for every image. When `campaign.json` has no copy yet, `generate` writes five `headlines` and five `primaryTexts` for Meta and Google campaigns, each on a different angle (one metered text-LLM call); `generate --refresh-copy` replaces them with a new set. If that call fails, or the network is another one, `generate` seeds them from your game's name and description. Review and edit them there before submitting.

- **Meta:** 1–5 headlines (≤ 40 characters each) and 1–5 primary texts (≤ 125 characters each).
- **Google:** exactly 5 headlines (≤ 30 characters each) and exactly 5 descriptions (≤ 90 characters each). The manifest still calls the descriptions `primaryTexts` for the shared schema; the Google adapter maps them to its `descriptions` assets. The shorter 30-character headline limit keeps one copy set valid for Google App campaigns and Demand Gen.

The images themselves stay text-free, and the numbered per-creative sidecars (`square/0.json`, …) carry only prompt / seed / references — **not** copy. Putting copy in a sidecar does nothing (a legacy `square/0.json` is read once for back-compat, but `campaign.json` is the source of truth). `submit` rejects placeholder, overlong, or incorrectly sized copy before uploading assets.

## 4. Submit for review

```bash
rundot marketing submit --name spring-push
```

This uploads your assets and submits the campaign. The campaign is created **paused** — it is **not spending yet**, and your credits aren't touched yet either (the budget is only charged once the campaign flights). The RUN.world team reviews it, and once approved it's flighted (goes live).

You'll see the campaign move through these states (visible via `rundot marketing status`):

| Status | Meaning |
| --- | --- |
| `pending-review` | Submitted and waiting for review. Not spending. Left unreviewed for 14 days, it's auto-rejected. |
| `flighted` | Approved and live. Spending against its total budget, paced over the flight window. |
| `rejected` | Not approved. Not spending. |
| `paused-by-creator` | You paused it. Not spending, but its prepaid budget is **retained**, not refunded — `resume` picks up right where it left off. |
| `paused-external` | Paused by RUN.world because the campaign was changed outside `rundot marketing`. Not spending; budget is **retained**. `resume` to continue. |
| `auto-paused-performance` | Auto-paused by the performance guard for clear underperformance. Budget is **retained**, not refunded — `cancel` it if you're done, or leave it paused. `stats`/`status` show the reason. |
| `completed` | Finished on its own — spent its full budget or reached the end of its flight window. The unspent remainder (if any) is refunded automatically. |
| `cancelled` | You stopped it permanently. The unspent remainder is refunded. |

## Reviewing performance

Check a campaign's status and budgets:

```bash
rundot marketing status --name spring-push
```

Pull performance metrics (spend, impressions, clicks, CTR, installs, CPI, revenue, ROAS, and more):

```bash
# Last 30 days as a table (default)
rundot marketing stats --name spring-push

# As CSV for a spreadsheet
rundot marketing stats --name spring-push --days 30 --format csv > spring-push.csv
```

`stats` keeps cost (CPI / CPA / ROAS) as the primary signal. Its **CVR** column is empty for mobile app installs, because the install count and the click count cover different periods; for RUN first-session installs it shows **RUN CVR** (first game sessions ÷ clicks). It flags a campaign whose CTR is well below the ~1% gaming benchmark with a benchmark-relative, post-learning soft advisory (judge creatives only after the ~7-day learning phase). If a campaign was auto-paused by the performance guard, `stats` shows that and the reason it was killed.

{% hint style="info" %}
Some metrics (reach, CTR, conversions) show `—` in a table or a blank cell in CSV when the ad network didn't report them. That means **no data**, not zero.
{% endhint %}

List all your campaigns with their latest numbers:

```bash
rundot marketing list
```

## Managing a live campaign

```bash
# Change the total budget in credits. Use multiples of 10 credits (1 cent).
# The network spends this total over the remaining flight.
rundot marketing budget --name spring-push --credits 750000

# Turn specific platform legs on/off without changing the total
rundot marketing budget --name spring-push --platforms ios,android --credits 750000

# Ongoing campaigns: change the daily rate (min 1,000 credits/day).
# Takes effect now; the rest of the current 3-day window is re-paced to it.
# Not yet available on live Google or no-end-date Meta campaigns.
rundot marketing budget --name evergreen --daily-budget 100000

# Lengthen the flight window without touching the budget (money-neutral)
rundot marketing extend --name spring-push --add-days 7

# Pause spending — budget is retained, not refunded — and resume later
rundot marketing pause --name spring-push
rundot marketing resume --name spring-push

# Permanently stop a campaign and refund whatever's unspent
# (--note is optional: it tells the RUN team why)
rundot marketing cancel --name spring-push --note "CPI too high, relaunching with new art"
```

A few rules worth knowing:

- **Before it's flighted**, changing the budget is free — nothing has been charged yet.
- **After it's flighted**, raising the budget charges the difference immediately; lowering it refunds the difference only once the campaign ends.
- **Budget changes work pre-review or once flighted; extending the window needs a flighted campaign.** Either way, a paused campaign must be resumed first — you can't change the budget or the window while it's paused.
- **A campaign already submitted can't have its creative, copy, targeting, or platforms changed** — only its budget and flight length are ever editable. To change anything else, `cancel` and submit again under a new name (names can't be reused, even after cancelling).

## Paying for ad spend

Campaigns are funded from your RUN.world **credits**. A few things to know:

- A campaign never spends until it's approved and flighted by the RUN.world team — nothing is charged at `submit`.
- **Your entire campaign budget is charged up front, the moment it's flighted** — not a little each day. There's also a flat, non-refundable **5,000-credit flight fee**. If your balance can't cover the budget plus that fee, flighting is blocked until you top up.
- Ad spend uses the provider-cost conversion of **1,000 credits per $1 USD**, times a small ad-spend markup (currently **1.05×**) applied to the USD amount first. Credit top-ups use a separate purchase rate: at the current default, **$1 USD adds 500 credits**. Use the ad-spend rate, not the top-up rate, when estimating campaign debits.
- **Pausing does not refund anything** — your prepaid budget is retained so `resume` can pick up exactly where it left off. Only a **terminal** stop refunds the unspent remainder: `cancel`, or the campaign concluding on its own (`completed`) when it spends its full budget or its flight window ends.

If a budget change or flight is blocked for insufficient credits, top up your balance and try again.

## Asset specifications

Generated and hand-uploaded assets must meet these specs (the CLI validates them before submit):

### Images

These are network-agnostic source creatives; each provider reshapes them to its own slots (Meta dynamic creative; Google letterboxes the square/vertical into 1.91:1 + 1:1 and uses the landscape source directly; Reddit as-is).

| Kind | Aspect Ratio | Size (px) | Format | Max File Size | Max Variants | Used by |
| --- | --- | --- | --- | --- | --- | --- |
| Square | 1:1 | 1080 × 1080 | PNG | 8 MB | 10 | every network |
| Vertical | 9:16 | 1242 × 2208 | PNG | 8 MB | 10 | Meta only |
| Landscape | 1.91:1 | 1200 × 628 | PNG | 8 MB | 10 | Meta, Google |

`generate` produces whichever of these your `--network` actually uses — you don't have to opt in with `--kind`. Only the `square` creative is required at submit; `vertical` and `landscape` stay optional even for a network that normally uses them.

Generated `square` and `landscape` creatives are checked for baked-in text after generation. At **4% or more** detected text coverage, generation still succeeds and the CLI flags the creative for review. The 4% value is an advisory threshold; creatives are not rejected or discarded solely because they cross it.

### Video (optional)

| Property | Value |
| --- | --- |
| Format | MP4 |
| Duration | 15–30 seconds |
| Max file size | 100 MB |

Video is hand-uploaded (not AI-generated).

### Playable ads (Google, Meta, Unity)

Include an interactive playable built directly from your Vite game project (no `vite.config.ts` edits required — see [Ad-network playables](api/PLAYABLE.md#ad-network-playables-google-meta-unity)).

| Network | How to enable | Artifact | Max size (decimal) | Companion assets |
| --- | --- | --- | --- | --- |
| Google Ads (app legs only) | `--with-playable` | `playable/0.zip` (root `index.html`, ≤ 512 files, ≤ 25 MB inflated) | 5,000,000 bytes (5 MB) | Standard Google app creatives + copy |
| Meta (app legs only, CBO) | `--with-playable` | `playable/0.html` (single-file HTML) | 2,000,000 bytes (2 MB) | Feed images + 1 lead-in MP4 in `video/` (`generate` creates a lead-in video from your `video` brief when none is supplied, which bills video generation credits) |
| Unity Ads (beta) | `--creative-format playable` or `video+playable` | `playable/0.html` (single-file HTML, MRAID 3.0) | 5,000,000 bytes (5 MB) | `playable`: 0 images, 0 video; `video+playable`: 0 images, 1 MP4 |

To turn off a Google or Meta playable, run `rundot marketing prepare --name <campaign> --override --with-playable false`. To switch a Unity campaign back to video, use `--creative-format video` with `--override`. The CLI keeps the old file on disk and excludes it from the campaign.

Your game must call `RundotGameAPI.playable.cta()` from its install button. The build fails when no code calls it. A playable has no CDN: list the files from `public/cdn-assets/` that the ad uses in `playable.cdnAssets` (see [Pack CDN assets](api/PLAYABLE.md#pack-cdn-assets)). If the ad asks for a file that is not packed, `rundot marketing preview` shows a red banner with the path.

Running `rundot marketing generate --name <campaign>` builds the playable via `npx vite build --mode playable-<network>` into a temporary `dist-playable/<network>-<runId>` folder, copies it into `playable/0.<ext>`, validates offline rules locally, and deletes the temporary folder. Run `rundot marketing preview --name <campaign>` to launch a local loopback HTTP simulator (`localhost`) with strict offline CSP enforcement and simulated Google `ExitApi`, Meta `FbPlayableAd`, or Unity MRAID hooks before submitting.

### Reference images

| Property | Value |
| --- | --- |
| Max count | 4 |
| Max size per file | 5 MB |
| Formats | PNG, JPEG, WebP |
| URLs | HTTPS URLs accepted (no upload needed) |

## Content moderation

All campaigns are moderated before they reach the ad network. Headlines, body copy, and prompts are checked for profanity and policy violations, and generated/uploaded images and video are scanned. Anything that fails moderation rejects the submission with a descriptive error, so keep creatives and copy advertising-policy compliant.

## Command reference

All commands live under `rundot marketing`. Meta Android commands are General Availability (GA) and do not require any flags. Beta networks (`google`, `reddit`, `run`, `unity`) and beta platforms (`ios`, `web`) require `RUNDOT_BETA_FEATURES=1`.

| Command | Purpose |
| --- | --- |
| `prepare` | Scaffold a campaign and write `campaign.json`. |
| `generate` | Generate source creatives (AI). |
| `composite` | Overlay a logo or image onto a generated asset. |
| `refs` | Build the reference palette for generation. |
| `tips` | Print prompt-writing guidance and asset requirements. |
| `submit` | Upload assets and submit the campaign for review. |
| `status` | Show a campaign's status, budgets, and IDs. |
| `preview` | Render a local preview of a prepared campaign. |
| `stats` | Show performance metrics. |
| `list` | List all campaigns with their latest snapshot. |
| `budget` | Adjust a campaign's total budget, or turn platform legs on/off. |
| `extend` | Lengthen a live campaign's flight window without changing its budget. |
| `pause` | Pause a live campaign (budget is retained, not refunded). |
| `resume` | Resume a paused campaign. |
| `cancel` | Cancel a campaign permanently (refunds the unspent budget). |

## How-tos

### Launch a campaign end-to-end

```bash
# Meta Android is GA and needs no beta setting (set RUNDOT_BETA_FEATURES=1 only for beta networks/platforms)
rundot marketing prepare  --name spring-push --platforms android --genre puzzle --art-style chibi
# edit prompts + fill headlines/primaryTexts in campaign.json, then:
rundot marketing generate --name spring-push
rundot marketing submit   --name spring-push
```

The campaign is submitted **paused** and starts spending only after the RUN.world team approves and flights it.

### Target specific countries and ages

```bash
rundot marketing prepare  --name brazil-mx --platforms android --countries BR,MX --age-min 21 --age-max 45
rundot marketing generate --name brazil-mx
rundot marketing submit   --name brazil-mx
```

Omit any flag to keep the default for that dimension (default audience: US, ages 18–65).

### Read performance as a spreadsheet

```bash
rundot marketing stats --name spring-push --days 30 --format csv > spring-push.csv
```

# Share an update (launch packet)

`rundot marketing` is *paid* user acquisition. A **launch packet** is the *organic* counterpart: when you ship an update, RUN.world writes platform-ready posts (X, Reddit, TikTok, Instagram, Discord), mints tracked links so plays from your posts are attributed back to you, and gives you a posting checklist.

{% hint style="info" %}
**Paid vs. organic.** Use `rundot marketing` to *spend* on ads. Use `rundot socials` to share an update to your own audience for free. They're independent — use either or both.
{% endhint %}

## How it works

```
rundot socials prepare       →  RUN.world writes drafts + tracked links for each platform
rundot socials status        →  see the posting checklist (what's posted, what's pending)
rundot socials open <plat>   →  print the caption + a prefilled composer URL to post
rundot socials mark-posted   →  record the URL once you've posted (so @RUN can amplify it)
```

Discord is **auto-posted** server-side (if you've configured a webhook). Every other platform is **composer-assisted**: RUN.world gives you the caption and a prefilled composer link, and you click publish.

All commands run from your game's project directory and use the same game config as `rundot deploy`. Add `--game-id <id>` to target a specific game.

## 1. (One-time) configure your social profile

Your social profile is **per-creator, not per-game** — set it once and it applies to every game you publish. It customizes the generated copy and enables Discord auto-posting. It's optional — `prepare` works without it — but setting at least a Discord webhook is recommended.

```bash
rundot socials profile set \
  --discord-webhook "https://discord.com/api/webhooks/…" \
  --tone "hyped but humble" \
  --hashtags "indiegame,h5games" \
  --cta "Play now,Drop a comment" \
  --footer "Made with RUN.world" \
  --discord-username "yourname" \
  --discord-role-ping "123456789012345678"
```

| Option | Purpose |
| --- | --- |
| `--discord-webhook <url>` | Discord incoming webhook. Stored as a write-only secret and used to auto-post. |
| `--tone <text>` | Copy tone, e.g. `"hyped but humble"`. |
| `--hashtags a,b,c` | Hashtags to weave into captions. |
| `--cta "a,b"` | Preferred calls-to-action. |
| `--footer <text>` | Footer appended to copy. |
| `--discord-username <name>` | Your handle in RUN's community Discord. |
| `--discord-role-ping <roleId>` | Discord role id to ping on announcements. |

Inspect the current profile any time:

```bash
rundot socials profile show
```

### Setting up the Discord webhook

In **your** Discord server: **Server Settings → Integrations → Webhooks → New Webhook**, pick the announcement channel, **Copy Webhook URL**, then pass it to `profile set --discord-webhook`. RUN.world stores it as a write-only secret; `profile show` only reports whether it's configured, never the URL itself. Your webhook is stored once on your creator profile and reused across all your games. Without a webhook, Discord is skipped (the other platforms are unaffected).

## 2. Prepare a launch packet

```bash
rundot socials prepare
```

This generates drafts for all platforms against your latest public version. If a Discord webhook is configured, the Discord announcement is **posted immediately**; the rest are left as drafts for you to post.

| Option | Purpose |
| --- | --- |
| `--update latest` | Which release to promote. `latest` (default) or a specific `versionNumber`. |
| `--platforms x,reddit,tiktok,instagram,discord` | Limit to specific platforms (default: all). |
| `--force` | Re-post to Discord even if this version was already auto-posted (idempotent by default). |
| `--json` | Machine-readable output. |
| `--game-id <id>` | Target a specific game. |

Each draft includes three caption variants (`punchy` / `sincere` / `playful`), a tracked link, and any `warnings` (for example, a variant that exceeds X's 280-character limit — the text is never silently truncated).

## 3. Check the posting checklist

```bash
rundot socials status
```

Shows each platform's mode (auto/composer), status (ready / auto-posted / posted), and tracked link.

## 4. Open a composer and post

```bash
# Prints the caption + a prefilled composer URL for X
rundot socials open x

# Pick a caption variant (1–3) and, for Reddit, a target subreddit
rundot socials open reddit --variant 2 --target IndieGaming
```

Copy the printed caption, open the URL, and publish.

To be walked through the checklist one platform at a time, use `next` instead of picking a platform yourself — it prints the next unposted platform with its caption and prefilled composer URL:

```bash
rundot socials next                       # the next unposted platform to act on
rundot socials next --variant 2           # pick a caption variant (1–3)
rundot socials next --target IndieGaming  # subreddit, when the next step is Reddit
```

`next` accepts the same `--packet`, `--json`, and `--game-id` options as the rest of the flow.

### Per-platform behavior

| Platform | Behavior |
| --- | --- |
| **Discord** | Auto-posted via your webhook. No composer to open. |
| **X** | Composer-assisted. `open x` prints a prefilled tweet URL. |
| **Reddit** | Composer-assisted. `open reddit --target <subreddit>` prints a prefilled submit URL with title + body. |
| **TikTok / Instagram** | No prefilled web composer — copy the caption and post from the app. |

### Link placement

Captions aren't equally link-friendly across platforms, so each draft tells you where the tracked link goes:

- **inline** — the tracked link goes directly in the post (e.g. X, when it doesn't hurt reach).
- **reply** — post the caption first, then add the link + `@RUN` in a reply, which keeps the main post's reach. `open` prints the reply text for you.
- **search** — the platform isn't clickable (TikTok / Instagram). Put the game name and key art on-screen and use the `Search "{game}" on @RUN` call-to-action so viewers can find it in the RUN app.

## 5. Mark posts as published

Once a post is live, record its URL. RUN.world amplifies marked posts from **@RUN**, and it keeps your checklist accurate.

```bash
rundot socials mark-posted x --url https://x.com/you/status/123
```

| Option | Purpose |
| --- | --- |
| `--url <url>` | The published post URL (required). |
| `--packet latest` | Which packet to mark (defaults to the latest). |
| `--game-id <id>` | Target a specific game. |

## 6. Verify which steps are finished

Posting isn't the finish line. A step counts as **finished** once it's both:

1. **Posted** — Discord auto-posts; the others are recorded via `mark-posted` (and, where we can, confirmed live on the platform).
2. **Clicked by someone who isn't you** — at least one click on that step's tracked link from a profile that isn't yours.

```bash
rundot socials verify
```

Each platform reports one of three states:

- **not posted** — nothing's up yet.
- **awaiting click** — it's posted, but no one other than you has clicked the link yet. It's *not* done — RUN.world is waiting for **1 click that isn't you** before the step counts.
- **finished ✓** — posted *and* clicked by someone other than you.

TikTok and Instagram have no tracked link (search-only), so they can be marked posted but aren't finishable here.

```bash
rundot socials verify --json            # machine-readable, includes each row's state
rundot socials verify --packet <id>     # a specific packet
```

## (Optional) Generate a promo image

`promo` renders platform-sized promo art grounded in the game's description,
thumbnail, and useful images from its deployed build. Every image returned by the
provider is saved; multiple results receive numbered filename suffixes. TikTok and
Instagram are search-only, so add the game name when composing the final post.

```bash
# Generate from the game in the local config
rundot socials promo --platform instagram

# Add creative direction without losing the server-selected game references
rundot socials promo --platform x --prompt "focus on the crystal portal" --out ./key-art.png

# Compare a supported Gemini or GPT image model with the same grounding
rundot socials promo --platform x --model gpt-image-2 --out ./gpt-key-art.png
```

| Option | Purpose |
| --- | --- |
| `--platform <p>` | Platform to size for (required): `discord`, `x`, `reddit`, `tiktok`, `instagram`. |
| `--game-id <id>` | Game id; defaults to the local game config. |
| `--prompt <text>` | Optional creative direction; canonical game grounding still applies. |
| `--model <id>` | Supported Gemini or GPT image model; list choices with `rundot generate image-models`. |
| `--out <path>` | Output path; multiple results receive `-1`, `-2`, … suffixes. |
| `--json` | Machine-readable output, including the resolved model and every saved image in `images`. |

## Command reference

All commands live under `rundot socials` and are generally available.

| Command | Purpose |
| --- | --- |
| `prepare` | Generate a launch packet (auto-posts Discord if configured). |
| `status` | Show the posting checklist. |
| `open <platform>` | Print the caption + composer URL for a platform. |
| `next` | Show the next unposted platform to act on (caption + composer URL). |
| `promo --platform <p>` | Generate a platform-sized promo image. |
| `mark-posted <platform> --url <url>` | Record a published post URL. |
| `verify` | Check which steps are finished (posted + ≥1 non-creator click). |
| `profile set` | Configure webhook / tone / hashtags / footer / CTAs / role-ping. |
| `profile show` | Show the current social profile. |

## How-tos

### Promote an update end-to-end

```bash
rundot socials profile set --discord-webhook "https://discord.com/api/webhooks/…"  # one-time
rundot socials prepare                       # Discord auto-posts; others become drafts
rundot socials open x                         # copy caption, open composer, publish
rundot socials mark-posted x --url https://x.com/you/status/123
rundot socials status                         # confirm the checklist
rundot socials verify                         # which steps are finished (posted + a non-creator click)?
```

## Compare foreground play

The updated RUN host records `active_play_60s_v1` after 60 seconds of ready
foreground time. This automatic signal helps 1p and 3p creators compare play
through the same analytics path. It requires no advertising code in a game.
Read the existing `top_custom_events_30d` and `custom_event_metrics_30d` exports
with `rundot analytics export`. See [foreground play telemetry](api/ANALYTICS.md#automatic-foreground-play-telemetry)
for the fields and report limits.
Mini-player event counts use this path too. Verify mini-player identity and
platform fields before you compare player or session counts between hosts.

This is client-reported telemetry. It does not establish retained users or
change network optimization. Existing game D1 measures returns to the
promoted game. Existing platform D1 measures returns to the platform. Keep
these measures separate from the new foreground threshold event.
