# KinCal content packs

Official downloadable menu packs for **Offline Calorie Tracker (KinCal)**.

| File | Purpose |
|---|---|
| `manifest.json` | Pack catalogue read by the app (versions, sizes, SHA-256, StoreKit product IDs, `price_thb` for DEBUG local test mode, compare note) |
| `packs/thai-staples.json` | **Thai Staples** — 50 Thai dishes · **฿39** one-time IAP `com.nu.kincal.pack.thai_staples` (starter / bait tier) |
| `packs/thai-complete.json` | **Thai Complete** — **215** Thai dishes incl. **24 desserts + 15 specialty drinks** · **฿49** one-time IAP `com.nu.kincal.pack.thai_complete` (best value; includes all 50 Staples dishes) |
| `packs/world-staples.json` | **World Staples** — 50 iconic world dishes from 30+ cuisines · **฿39** one-time IAP `com.nu.kincal.pack.world_staples` (starter / bait tier) |
| `packs/world-complete.json` | **World Complete** — **220** world dishes (190 savory + **18 desserts + 12 drinks**) · **฿49** one-time IAP `com.nu.kincal.pack.world_complete` (best value; includes all 50 World Staples dishes) |

Two independent catalogues: **Thai** and **World**. Each has a ฿39 starter (50 dishes) and a ฿49 best-value pack (215 / 220 dishes). Buy either family or both; installing a Complete pack **supersedes** its own Staples pack (no duplicate dishes). Thai and World do not overlap (World contains no Thai dishes).

## Why two tiers per family?

- **฿39 Staples** = low-friction entry (50 dishes · ~฿0.78/dish).
- **฿49 Complete** = only ~฿10 more, but **4.3–4.4× the content** (Thai 215 ≈ ฿0.23/dish; World 220 ≈ ฿0.22/dish) + desserts and drinks. It **supersedes** its Staples pack when both are installed. The bait/decoy structure makes Complete the obvious choice while keeping a low-price entry.
- **Free in the base app:** 129 menus (122 world/Thai recipes + 7 basic Thai tea/coffee drinks) + the ability to compose any drink or meal from ingredients yourself (no pack needed). Basic Thai tea/coffee drinks are free; Complete adds specialty drinks and desserts.
- **World** covers 30+ cuisines (Italian, French, British, German/Austrian, Central/Eastern European, Nordic, American, Canadian, Mexican/Central American, Caribbean, South American, Chinese regional, Taiwanese, Japanese, Korean, Indian regional, Pakistani/Bangladeshi/Sri Lankan/Nepali, Vietnamese, Indonesian/Malaysian/Singaporean, Filipino/Burmese/Cambodian/Lao, Lebanese/Syrian/Palestinian/Turkish/Iranian/Iraqi/Gulf, North African, Ethiopian/Eritrean, Nigerian/Ghanaian/Senegalese/Kenyan/South African/Somali). **No Thai dishes** — those live in the Thai packs.
- **World Complete** = 50 World Staples (first 50 in the file) + 170 new dishes = 220: **190 savory + 18 desserts + 12 non-alcoholic drinks**. 103 dishes ask protein, 37 ask carb (rice/noodles/potato), 8 drinks ask milk, 30 desserts/drinks have a sweetness slider + 0-kcal sweetener.
- **Pricing research (2026-12-21, not locked):** Thai App Store price points equalized from USD (App Store Connect data via [MetaRun](https://metarun.dev/guides/app-store-price-tiers) and [Obelisk](https://obelisk.club/tools/app-store-price-points)): $0.99→฿29, $1.99→฿79, $2.99→฿99, $3.99→฿149, $4.99→฿199. Calorie apps in Thailand anchor much higher: MyFitnessPal ฿349/month or ฿1,750/year; Lose It! lifetime ฿1,990; NubCal lifetime ฿1,490–3,990; WiseMeal lifetime ฿399; GinFit weekly ฿179–299 / yearly ฿799–1,490. Recipe packs typically $0.99–$3.99 per pack (Cooking Mama recipe packs $3.99, bundle $15.99; The Curry Guy single recipe $0.99, unlock-all $24.99; Chef Pro $1.99 one-time). **฿39/฿49 sits below Apple's $1.99 (฿79) tier and at the low end of recipe-pack pricing** while staying under the ฿50 impulse threshold: 4.4× content for ฿10 more, one-time, no subscription. Approximate net per sale at the 15% Small Business rate after Thai VAT: ฿39→~฿31, ฿49→~฿39. If World is expanded to 300+ dishes or bundled with Thai, raise Complete to ฿59–79 / bundle ฿89; the current ฿49 is a launch price, not a lock.
- Current artifacts: Thai Staples 50 / 276,052 B / `fa949832…`; Thai Complete 215 / 1,081,569 B / `3cbd48b6…`; World Staples 50 / 280,056 B / `8c847c9d…`; World Complete 220 / 1,237,552 B / `32001dda…` (verify against `manifest.json`).
- Upgrading: Apple non-consumables don't support upgrade credit; a Staples buyer who later buys Complete pays both (not launched yet; bait is intended to make most users pick Complete).
- Price note: ฿39/฿49 are custom THB points to confirm in App Store Connect (fallback: nearest THB points; update `compare_note_*` / copy if final prices differ). ฿50 may not be an available point; ฿49 is used everywhere.

## What's inside

- Each dish is **one entry per dish type** (no separate pork/chicken/beef variants). Generic dishes include `variant_groups`:
  - `protein` — e.g. Lasagna default beef → chicken/pork/lamb/shrimp/fish/tofu/beans/paneer/none
  - `carb` — rice (white/brown/quinoa/none), noodles (egg/rice/none), or potato (potato/sweet potato/none) where authored
  - `milk` (drinks) — none / whole / soy / almond / coconut milk (Thai drinks also condensed/evaporated)
- **Desserts (Thai 24 / World 18) and drinks (Thai 15 specialty + 7 free / World 12)** include a `sweetness` config: a **0–100% sweetness slider** that scales sugar/honey/syrup rows, plus a **0-kcal sweetener** toggle (stevia) that drops sugar calories to 0 while coconut milk/milk fat remains as selected.
- Answers are asked before the result/Log (protein → carb → milk), and remain editable in the estimator.
- Every dish also carries `match_labels` for the app's Photo Decision Index (label → dish/template); the index computes cooking-oil, coconut, hidden-sugar, sweetness, portion/size and swap levers/impact from the recipes — see the app repo `docs/PHOTO_INDEX_DESIGN.md`.

## How it works

- Recipes reference ingredients in the app's bundled `foods.sqlite` (by `slug` or USDA `fdc_id`); kcal/macros are computed from those ingredients at build time.
- The app downloads, verifies SHA-256/schema, validates that every ingredient and variant option resolves, stores the pack locally, and merges dishes into Add-ingredient / Quick-log search. Installed packs work offline.
- Paid packs are unlocked via StoreKit (non-consumable, restore supported). The bundled 129 menus and all core features remain free and offline.

## Privacy

Downloading/purchasing only touches the network for menu JSON from this repo and Apple StoreKit. Food photos, diary entries, weight and profile never leave the device.

## Source & build

Content lives in the app repo under `data/content/` + `data/packs/`; build all packs + manifest with:

```bash
python3 tools/foodlab/enrich_complete_pack.py   # Thai: merge 50 staples + drafts, add variant/sweetness configs
python3 tools/foodlab/enrich_world_packs.py     # World: merge 50 bait + 170 new, add variant/sweetness configs
python3 tools/foodlab/build_all_content_packs.py
python3 tools/foodlab/build_photo_index.py      # Photo Decision Index over base + installed packs
python3 tools/foodlab/calibrate_photo.py
python3 tools/foodlab/validate_photo_index.py
```

World recipes were drafted in `data/content/world/complete/*.json` by cuisine region and validated with `tools/foodlab/check_world_drafts.py`; bait is selected in `data/content/world_bait_selection.json`. Pack menus are approximate recipes (editable in-app) built from the app's ingredient database; they are not medical or dietary advice.

## Monetization note

This repo is public for simple static hosting. The in-app StoreKit gate prevents casual unpaid use, but pack files are publicly reachable; see the app repo `docs/CONTENT_PACKS.md` for the v2 signed-URL hardening plan.
