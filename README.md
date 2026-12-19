# KinCal content packs

Official downloadable menu packs for **Offline Calorie Tracker (KinCal)**.

| File | Purpose |
|---|---|
| `manifest.json` | Pack catalogue read by the app (versions, sizes, SHA-256, StoreKit product IDs, best-value note) |
| `packs/thai-staples.json` | **Thai Staples** — 50 Thai dishes · **฿39** one-time IAP `com.nu.kincal.pack.thai_staples` (starter / bait tier) |
| `packs/thai-complete.json` | **Thai Complete** — **215** Thai dishes incl. **24 desserts + 15 specialty drinks** · **฿49** one-time IAP `com.nu.kincal.pack.thai_complete` (best value; includes all 50 Staples dishes) |

## Why two packs?

- **฿39 Thai Staples** = low-friction entry (50 dishes · ~฿0.78/dish).
- **฿49 Thai Complete** = only ~฿10 more, but 4.3× the content (215 dishes · ~฿0.23/dish) + 24 desserts + 15 specialty drinks. It **supersedes** Staples when both are installed (no duplicate dishes). This bait/decoy structure makes Complete the obvious choice while keeping a low-price entry.
- **Free in the base app:** basic Thai tea/coffee drinks (ชาไทย, ชาเขียวเย็น, ชาดำเย็น, ชามะนาว, กาแฟเย็น, กาแฟดำ, โอเลี้ยง) + ability to build any drink from ingredients yourself (no pack needed). Complete adds specialty drinks (โกโก้, นมชมพู, น้ำลำไย, น้ำมะนาว, น้ำขิง, น้ำกระเจี๊ยบ, น้ำแตงโม, น้ำส้ม, เก๊กฮวย ฯลฯ).
- Current artifact: Staples 50 dishes / 276,052 bytes / `fa949832…`; Complete 215 dishes / 1,081,569 bytes / `3cbd48b6…` (verify against `manifest.json`).
- Upgrading: Apple non-consumables don't support upgrade credit; a Staples buyer who later buys Complete pays both (not launched yet; bait is intended to make most users pick Complete).
- Price note: ฿50 may not be an available App Store price point; we recommend **฿49** (or ฿50 if available in App Store Connect). Update `compare_note_*`/price copy if the final price differs.

## What's inside

- Each dish is **one entry per dish type** (no separate pork/chicken/beef variants). Generic dishes include `variant_groups`:
  - `protein` — e.g. แกงเผ็ด default roast duck → pork/chicken/beef/shrimp/fish/tofu/none
  - `carb` — rice (white/brown/sticky/vermicelli/none) or noodles (rice/egg/glass/none)
  - `milk` (drinks) — none / condensed / evaporated / fresh / soy / coconut milk
- **Desserts (24) and specialty drinks (15)** include a `sweetness` config: a **0–100% sweetness slider** that scales sugar/honey/syrup rows, plus a **0-kcal sweetener** toggle (stevia) that drops sugar calories to 0 while coconut milk/milk fat remains as selected.
- Answers are asked before the result/Log (protein → carb → milk), and remain editable in the estimator.

## How it works

- Recipes reference ingredients in the app's bundled `foods.sqlite` (by `slug` or USDA `fdc_id`); kcal/macros are computed from those ingredients at build time.
- The app downloads, verifies SHA-256/schema, validates that every ingredient and variant option resolves, stores the pack locally, and merges dishes into Add-ingredient / Quick-log search. Installed packs work offline.
- Paid packs are unlocked via StoreKit (non-consumable, restore supported). The bundled 122 menus and all core features remain free and offline.

## Privacy

Downloading/purchasing only touches the network for menu JSON from this repo and Apple StoreKit. Food photos, diary entries, weight and profile never leave the device.

## Source & build

Content lives in the app repo under `data/content/` + `data/packs/`; build all packs + manifest with:

```bash
python3 tools/foodlab/enrich_complete_pack.py   # merge 50 staples + drafts, add variant/sweetness configs
python3 tools/foodlab/build_all_content_packs.py
```

Pack menus are approximate recipes (editable in-app) built from the app's ingredient database; they are not medical or dietary advice.

## Monetization note

This repo is public for simple static hosting. The in-app StoreKit gate prevents casual unpaid use, but pack files are publicly reachable; see the app repo `docs/CONTENT_PACKS.md` for the v2 signed-URL hardening plan.
