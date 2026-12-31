# Syncplay: Firearm Module (PROVISIONAL)

> **PROVISIONAL:** The deterministic firearm core has one production example
> consumer. Its API may change until a second genre proves the same contract.

Import the code-only module from:

<!-- syncplay-example: firearm-imports -->
```ts
import {
  createSyncplayFirearmSlice,
  firearmComponent,
  stepSyncplayFirearm,
  stepSyncplayFirearmWithInventory,
} from '@series-inc/rundot-syncplay/modules/firearm'
```

The module owns canonical magazine, cadence, reload, recoil, spread-sequence,
and trigger-edge state for authored semi-automatic or automatic weapons.
`stepSyncplayFirearmWithInventory` completes a reload atomically through the
public inventory/equipment API and consumes only the definition's exact ammo
item.

Aim, hit resolution, damage, teams, scoring, animation, audio, weapon switching,
attachments, chamber rules, and per-shell reloads remain caller-owned.

## Individual magazine tracking (`ammoMode: 'magazines'`)

Set `ammoMode: 'magazines'` with `initialMagazines` (an array of round counts
per pouch magazine) on `SyncplayFirearmDefinition` to track discrete partial
magazines instead of a flat reserve pool:

- **Retain reload (`reloadPressed: true`):** Swaps in the fullest magazine over
  `reloadFrames` and returns the partially spent magazine to the pouch, emitting
  `magazine-retained`.
- **Quick-drop reload (`quickDropReloadPressed: true`):** Faster reload over
  `quickDropReloadFrames` that discards remaining rounds in the active magazine,
  emitting `magazine-dropped`.
- **Magazine repack (`repackPressed: true`):** Consolidates rounds across pouch
  magazines over `repackFrames`, emitting `repack-completed`.

## Stable errors

| Code | Cause |
|---|---|
| `SYNCPLAY_FIREARM_CONFIG_INVALID` | The authored weapon definition is malformed. This covers the ID, magazine capacity, cadence, reload frames, trigger mode, recoil values, magazine config, and the spread sequence. |
| `SYNCPLAY_FIREARM_INPUT_INVALID` | The input contains invalid fields or non-boolean flags (`triggerHeld`, `reloadPressed`, optional `quickDropReloadPressed` / `repackPressed`). |
| `SYNCPLAY_FIREARM_CONTEXT_INVALID` | The frame context, the deterministic math, the reserve ammo count, or the inventory binding is malformed. |
| `SYNCPLAY_FIREARM_SLICE_INVALID` | The slice is noncanonical or cross-field invalid. Example: more reload frames remain than the definition allows, or a reload runs while the magazine is full. |
