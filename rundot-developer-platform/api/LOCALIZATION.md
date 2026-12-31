# Localization

The RUN host tells your game the player's language. Read it from the SDK and show your text in that language; never ask the player to pick one.

Both methods are top-level on `RundotGameAPI` and synchronous.

## Quick Start

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const locale = RundotGameAPI.getLocale()             // "pt-BR"
const language = RundotGameAPI.getLanguageCode()     // "pt"
```

| Method | Returns | Use it for |
| --- | --- | --- |
| `getLocale()` | `string` | Number, date and currency formatting with `Intl` (BCP 47 tag such as `en-US`, `pt-BR`). |
| `getLanguageCode()` | `string` | Picking which strings to show (`en`, `pt`, `es`, ...). |

The host reads the device language: the phone's system language in the RUN app, the browser language on the web. Outside the host (plain `vite dev`, tests) the mock answers `en-US` / `en`.

{% hint style="info" %}
Don't add a language picker or a "choose your language" prompt to your game, and don't infer the language from the player's name or region. `getLanguageCode()` already has it.
{% endhint %}

## Translating text without slowing down boot

Translations should cost players nothing on the way to first play. The pattern the RUN templates ship:

1. **English is bundled.** Keep every player-facing string in one English table in your code. It is the default and the fallback, so English players never fetch anything.
2. **Other languages come from the CDN.** Put one JSON file per language in `public/cdn-assets/i18n/<code>.json` (same keys as the English table). `rundot deploy` uploads it to the CDN.
3. **Load after the game is playable.** Fetch the player's file fire-and-forget once the game is running, then re-render. Never await it on the boot path. A missing file, a failed fetch or a missing key falls back to English.

```typescript
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

const en = {
  'menu.play': 'Play',
  'hud.score': 'Score: {score}',
} as const
type StringKey = keyof typeof en

let strings: Partial<Record<StringKey, string>> = {}

export function t(key: StringKey, vars?: Record<string, string | number>): string {
  const text = strings[key] ?? en[key]
  return vars ? text.replace(/\{(\w+)\}/g, (m, name) => (name in vars ? String(vars[name]) : m)) : text
}

// Call once, after the game is playable. Never throws.
export async function loadPlayerLanguage(onLoaded: () => void): Promise<void> {
  const code = RundotGameAPI.getLanguageCode().toLowerCase()
  if (code === 'en' || !/^[a-z]{2,3}$/.test(code)) return
  try {
    const blob = await RundotGameAPI.cdn.fetchAsset(`i18n/${code}.json`)
    strings = JSON.parse(await blob.text())
    document.documentElement.lang = code
    onLoaded() // re-render your UI
  } catch {
    // No translation for this language: stay in English.
  }
}
```

`public/cdn-assets/i18n/es.json`:

```json
{
  "menu.play": "Jugar",
  "hud.score": "Puntos: {score}"
}
```

The starter templates (`rundot init --template ...`) ship this as `src/i18n/` (`src/game/i18n/` in the Modules template), with a sample `es.json`. Add a language by adding its JSON file; add a string by adding it to the English table and then to each JSON file.

{% hint style="warning" %}
Don't block the loading screen on a translation, and don't bundle every language into your main script. Either one adds load time for every player. Keep the loading screen's own text short; it shows in English for the moment before the translation arrives.
{% endhint %}

## Formatting numbers and dates

Pass `getLocale()` to `Intl`, or use the SDK's helpers, which already apply it (see [Time API](TIME.md)):

```typescript
const locale = RundotGameAPI.getLocale()

new Intl.NumberFormat(locale).format(1234567.5)        // "1.234.567,5" in de-DE
new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }).format(Date.now())
score.toLocaleString(locale)

RundotGameAPI.formatNumber(0.42, { style: 'percent' }) // "42 %" in fr-FR
RundotGameAPI.formatTime(Date.now(), { timeStyle: 'short' })
```

## Testing another language locally

Mock mode answers `en-US`. To see your game in another language, set the mock locale before the SDK starts, for example in an inline script in `index.html` while you test:

```html
<script>window.__RUNDOT_GAME_MOCK__ = { ...(window.__RUNDOT_GAME_MOCK__ || {}), locale: 'es-ES', languageCode: 'es' }</script>
```

Remove it before you deploy. Inside RUN the host's value always wins.

## Best Practices

- Route every player-facing string through one lookup function, including button labels, toasts and `aria-label`s.
- Use `{name}` placeholders instead of joining sentence fragments; word order differs between languages.
- Leave room in layouts: German and Portuguese text often runs 30% longer than English.
- Keep proper nouns, product IDs and analytics event names out of the translation table.
