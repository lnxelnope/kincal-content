# KinCal content packs

Official downloadable menu packs for **Offline Calorie Tracker (KinCal)**.

| File | Purpose |
|---|---|
| `manifest.json` | Pack catalogue read by the app (versions, sizes, SHA-256, StoreKit product ID) |
| `packs/thai-staples.json` | **Thai Staples v2026.12.19** — 50 unique Thai dish types (paid one-time IAP `com.nu.kincal.pack.thai_staples`, suggested ฿39); 29 ask protein, 19 ask carb after selection |

## How it works

- Recipes reference ingredients in the app's bundled `foods.sqlite` (by `slug` or USDA `fdc_id`); kcal/macros are computed from those ingredients.
- Each dish is one entry per dish type (no separate pork/chicken/beef variants). Generic dishes include `variant_groups` (protein / carb) so the app asks e.g. "Which protein?" and "Which carb?" after the user picks the menu; answers replace only those ingredient rows and remain editable.
- Desserts/drinks include a `sweetness` config: a 0–100% sweetness slider scaling the sugar rows, plus a **0-kcal sweetener** toggle (stevia) that drops sugar calories to 0 while fat (coconut milk/milk) stays as selected.
- The app downloads, checks SHA-256 and schema, validates that every ingredient resolves, stores the pack locally, and merges dishes into Add-ingredient / Quick-log search. Installed packs work offline.
- Paid packs are unlocked via StoreKit (non-consumable, restore supported). The bundled 122 menus and all core features remain free and offline.
- Updates: bump `version` in the pack + manifest; owners see "Update" and download the new version free.

## Privacy

Downloading a pack only fetches menu JSON from this repo; purchases are handled by Apple StoreKit. Food photos, diary entries, weight and profile never leave the device.

## Source & build

Content lives in the app repo under `data/content/` + `data/packs/`; build with:

```bash
python3 tools/foodlab/build_content_pack.py
```

Pack menus are approximate recipes (editable in-app) built from the app's ingredient database; they are not medical or dietary advice.

## Monetization note

This repo is public for simple static hosting. The in-app StoreKit gate prevents casual unpaid use, but pack files are publicly reachable; see the app repo `docs/CONTENT_PACKS.md` for the v2 signed-URL hardening plan.
