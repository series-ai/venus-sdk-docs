---
icon: store
---

# Getting Your Game on Steam

RUN.world is also on Steam. Your game can appear there too, but Steam is curated. A game that passes the Steam check is eligible, not listed. RUN chooses which eligible games go on Steam.

## When the check runs

RUN checks your game for Steam after you make a version public. Only the public version counts: private builds are not checked.

Each new public version is checked again. While the check runs, the status says "Checking Steam eligibility…". If it stays there for a long time, wait or publish a new version.

## Where to see the status

| Place | What you see |
| --- | --- |
| Studio project hub | A Steam row in the header. When the game is not eligible, it lists what to fix and offers **Fix for Steam**, which opens Studio with a prompt to fix each problem. |
| Studio project list | An "On Steam" or "Not eligible for Steam" marker on the project. |
| `rundot game info` | A `Steam:` line. When the game is not eligible, it lists each problem with a link to the docs. `rundot deploy` reminds you to run it after you publish. |
| Notifications | A push notification and an inbox message when your game goes on Steam, or comes off it over something you can fix. |

The status is one of:

| Status | Meaning |
| --- | --- |
| Checking Steam eligibility… | The current public version is being checked. |
| Not eligible for Steam yet | The public version breaks at least one rule below. Fix it and publish a new version. |
| Eligible for Steam · in review by RUN | The public version passed. RUN is deciding whether to put it on Steam. |
| On Steam | Players on Steam can find and play your game. |
| Not selected for Steam | The game passed, but RUN did not choose it for Steam. |

`rundot game info` shows "Not public" when the game has no public version. Steam only looks at the public version.

## If a new version fails while your game is on Steam

Each new public version is checked before Steam players get it. While the check runs, your game is hidden on Steam. If the new version passes, it comes back. If it fails, your game stays off Steam until a version that passes is public. You get a push notification and an inbox message that list what to fix.

## The rules

### Ads

Steam does not show ads. On Steam, `capabilities.ads` is `false`, so a rewarded ad can never play there.

- **Hide ad UI when ads are unavailable.** Read `capabilities.ads` and hide every "watch an ad" control when it is `false`: buttons, offers and prompts. An ad-ready check such as `isRewardedAdReadyAsync()` is not enough.
- **Rewarded videos must be opt-in.** Only call `showRewardedAdAsync()` after the player taps a Watch Ad control.
- **Interstitials are fine.** `showInterstitialAd()` at break points is allowed. On Steam it does nothing.

See [Ad Monetization API](api/ADS.md#steam-listing) and [Runtime Environment](api/ENVIRONMENT.md). The `rundot-feature-ads` skill has a pattern that already follows these rules. Add it to your coding agent with:

```bash
rundot skills install rundot-feature-ads
```

### External login

A game on Steam cannot require players to sign in with an account outside RUN to play or progress. An optional sign-in is allowed.

### Content and policy

Steam does not allow:

- Content that the review finds breaks RUN's content rules.
- Real-money prizes, wagering, or cash or cryptocurrency contests.
- Scams, malware, credential phishing, or purchase traps.
- Content that promotes terrorism or violent extremist groups.
- Content that encourages or depicts suicide or self-harm.
- Collecting player personal data or private credentials the game does not need.

Remove or replace the content, then publish a new version.
