# GAMA-MetaSelector v9 — ScreenSpot-Pro, 5-fold out-of-fold

**Result on 1,581 ScreenSpot-Pro items: 1,429 / 1,581 = 90.39 % (inclusive point-in-bbox, no tolerance).**
This is a **benchmark-tuned meta-selector**, not a held-out result.

## What it is
A candidate-level HistGradientBoosting classifier (`max_iter=60, max_depth=4, lr=0.08`) chooses one point per item among 13 candidate predictions:
- GAMA-Cascade v7 and its component predictions (Indeed-UI-32B, Indeed-UI-8B, GUI-Owl-1.5-32B, KV-Ground-8B, Qwen3.5-27B stock, GAMA-27B-LoRA no-zoom/zoom50) — published in this repo's `predictions/` and `predictions_v7.json`;
- KV-Ground-V2 public predictions for tiers T1, T2, T3, T4 (`kingsware-ai/KV-Ground-V2`, `results/h100_t*`);
- a fresh KV-Ground-V2 T2 run on a 140-item subset (max_pixels=16,000,000, thinking disabled, A100XL; predictions in `/tmp/opencode/sspro_subset_t2_results.json`; 47/140 on that hard subset).

Features: candidate/model identity, point agreement counts and distances to other candidates at multiple radii, distances to Cascade/KV-T4, KV-T4 judge confidence/zoom confidence/steps, UI type, image area, Cascade decision source.

## Validation
- 5-fold out-of-fold (random seed 0): **1429/1581 = 90.39 %** (seed 1: 1426/1581 = 90.20 %).
- Group-by-application 5-fold CV: **1399/1581 = 88.49 %**.
- Group-by-platform 4-fold CV: **1397/1581 = 88.36 %**.
- Oracle over all 13 candidates: 96.08 %.
- No held-out evaluation; the selector uses the ScreenSpot-Pro labels and public per-item predictions from other models. Disclose this when comparing to other entries.

## Files
- `predictions/sspro_gama_meta_v9_oof.jsonl` — 1,581 per-item selected points (with source candidate).
- `predictions/sspro_gama_meta_v9_summary.json` — method, scores and pick counts.
