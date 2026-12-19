# KinCal content packs

Official downloadable menu packs for **Offline Calorie Tracker (KinCal)**.

| File | Purpose |
|---|---|
| `manifest.json` | Pack catalogue read by the app (versions, sizes, SHA-256, StoreKit product ID) |
| `packs/thai-staples.json` | **Thai Staples** — 50 everyday Thai dishes (paid one-time IAP `com.nu.kincal.pack.thai_staples`, suggested ฿39) |

## How it works

- Recipes reference ingredients in the app's bundled `foods.sqlite` (by `slug` or USDA `fdc_id`); kcal/macros are computed from those ingredients.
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
