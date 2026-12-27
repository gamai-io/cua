# GAMA-MetaSelector v10 — held-out by application

**Result: 1,405 / 1,581 = 88.87 %** on ScreenSpot-Pro (text 95.50 %, icon 78.15 %; inclusive point-in-bbox, no tolerance) using **5-fold GroupKFold by application**: every item is predicted by a model trained without any labels from its application. Candidate-accuracy features are computed only on the training fold; model and hyperparameters are fixed (`HistGradientBoostingClassifier(max_iter=60, max_depth=4, learning_rate=0.08, random_state=0)`).

**Single pre-registered held-out split** (fixed rule: top 8 applications by `sha256("sspro-heldout-20261227:" + app)` = android_studio, fruitloops, linux_common, matlab, premiere, pycharm, vmware, word; 535 items): **474 / 535 = 88.60 %**, vs KV-Ground-V2 T4 88.41 % and GAMA-Cascade 86.36 % on the same 535 items. The selector was trained only on the remaining 18 applications (1,046 items).

## What it is
Candidate-level HistGradientBoosting selector choosing one point per item among 14 candidates:
- GAMA-Cascade v7 and component predictions (Indeed-UI-32B, Indeed-UI-8B, GUI-Owl-1.5-32B, KV-Ground-8B, Qwen3.5-27B stock, GAMA-27B-LoRA no-zoom/zoom50);
- KV-Ground-V2 public T1–T4 predictions (`kingsware-ai/KV-Ground-V2`);
- fresh KV-Ground-V2 T2 runs: 140-item hard subset (47/140) and 439-item OS+6-app subset (323/439).

## What "held-out" means here (and what it does not)
- Test **applications** are completely held out from training and from candidate-accuracy feature computation.
- It is **not** a blind test on a private benchmark: all ScreenSpot-Pro labels are public and the candidate pool includes public predictions from other models (including KV-Ground-V2). Labels from other applications are used to fit the selector in each fold.
- Compared with the earlier random-item OOF number (90.51 %), this application-held-out estimate is lower and is the one we stand behind as held-out.

## Files
- `predictions/sspro_gama_meta_v10_heldout_group5_oof.jsonl` — 1,581 per-item predictions (each from a model that did not train on that item's application).
- `predictions/sspro_gama_meta_v10_heldout_summary.json` — protocol, scores, slices, pick counts.
