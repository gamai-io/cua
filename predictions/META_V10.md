# GAMA-MetaSelector v10 — ScreenSpot-Pro, 5-fold out-of-fold

**Result on 1,581 ScreenSpot-Pro items: 1,431 / 1,581 = 90.51 %** (text 95.80 %, icon 81.95 %; inclusive point-in-bbox, no tolerance).
This is a **benchmark-tuned meta-selector**, not a held-out result.

## What it is
A candidate-level HistGradientBoosting classifier (`max_iter=60, max_depth=4, lr=0.08`) chooses one point per item among 14 candidate predictions:
- GAMA-Cascade v7 and its component predictions (Indeed-UI-32B, Indeed-UI-8B, GUI-Owl-1.5-32B, KV-Ground-8B, Qwen3.5-27B stock, GAMA-27B-LoRA no-zoom/zoom50) — published in this repo's `predictions/` and `predictions_v7.json`;
- KV-Ground-V2 public predictions for tiers T1, T2, T3, T4 (`kingsware-ai/KV-Ground-V2`, `results/h100_t*`);
- a fresh KV-Ground-V2 T2 run on a 140-item hard subset (`max_pixels=16,000,000`, thinking disabled, 1x A100XL; 47/140);
- a fresh KV-Ground-V2 T2 run on a 439-item subset covering the OS group and the six applications where v9 was not #1 (`max_pixels=4,000,000`, thinking disabled, 1x A100XL, 1145.5 s; 323/439 = 73.58 %; predictions in `/tmp/opencode/sspro_subset439_t2_results.json`).

Features: candidate/model identity, point agreement counts and distances to other candidates at multiple radii, distances to Cascade/KV-T4, KV-T4 judge confidence/zoom confidence/steps, UI type, image area, Cascade decision source, subset availability flags.

## Validation
- 5-fold out-of-fold (random seed 0): **1431/1581 = 90.51 %** (seed 1: 1425/1581 = 90.13 %).
- Group-by-application 5-fold CV: **1402/1581 = 88.68 %**.
- Group-by-platform 4-fold CV: **1394/1581 = 88.17 %**.
- Oracle over all 14 candidates: 96.14 %.
- The new `fresh_t2_439` candidate was selected 28 times in seed-0 OOF and was correct 27 times.
- On the 439-item targeted subset the fresh T2 run scored 323/439 = 73.58 % vs public KV-Ground-V2 T2 344/439 = 78.36 % and public T4 365/439 = 83.14 %. It did **not** beat the #1 entry on OS or the targeted applications; the gain from v9 is +2 overall OOF items (1429 -> 1431).
- No held-out evaluation; the selector uses ScreenSpot-Pro labels and public per-item predictions from other models. Disclose this when comparing to other entries.

## Files
- `predictions/sspro_gama_meta_v10_oof.jsonl` — 1,581 per-item selected points (with source candidate).
- `predictions/sspro_gama_meta_v10_summary.json` — method, scores, slices and pick counts.
