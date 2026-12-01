# Claims, and what backs each one

Every number that appears in the README, on the website or in a model card is listed here with its status. The
status is not a judgement of the model; it is a statement about what a stranger can do with the artefact.

| # | claim | value | artefact | status |
|---|---|---|---|---|
| C1 | element-hit, ScreenSpot-Pro, full set | **85.71 %** (1,355/1,581) | `predictions_v7.json` + `tools/score.py` | **evidenced** — rescored here, stored flags agree 1,581/1,581 |
| C2 | text targets | **92.9 %** (908/977) | same | **evidenced** |
| C3 | icon targets | **74.0 %** (447/604) | same | **evidenced** |
| C4 | real desktop, 40 tasks | **36/40 = 90.0 %** | `predictions_realscreen_40.json` + `tools/score.py` (rows converted from `cua_40_contabo.json` on HF) | **evidenced** — pixel-space points and boxes, rescored here |
| C5 | JSON validity on those 40 | 100 % (40/40) | `cua-bench-2026-11/cua_40_contabo.json` (`json_rate`) | **reckoned from the file**, not rescored by this repo |
| C6 | latency p50 5.44 s / p95 8.06 s | — | same file (`p50_ms`, `p95_ms`) | **as-recorded**, 2 MP service, single host |
| C7 | 8B single-shot, 400-item subset | 64.5 % (258/400) | `recorded/predictions_8b_400.as-recorded.json` (per-sample pred/gt/ok) | **as-recorded, not re-scorable here** — the points are in a normalised coordinate space and the file stores no image dimensions, so point-in-box cannot be recomputed without the original screenshots. Fix forward: every new prediction record carries `coord_space` and `image_size`. |
| C8 | 27B, full set | 71.73 % / 78.05 % (+50 % zoom), text 83.0/87.1, icon 53.5/63.4 | `lumi-vl-27b-cua` model card | **card-reported** — no predictions published, not re-runnable by a reader |
| C9 | baselines (Indeed-32B 82.61, GUI-Owl 80.86, KV-Ground 80.20, Indeed-8B 80.33, Qwen3.5-27B 77.48) | — | `sspro-repro-baselines` (README only) | **withdrawn** — a harness was run on LUMI-G, but no per-item output was published and the repo has no files; the table is being removed from the cards and the site |

## Rules this table enforces

1. A number in the README must appear here with a status.
2. `evidenced` means: the artefact is in this repository and `tools/score.py` reproduces the value.
3. `as-recorded` means the file exists but cannot be recomputed from it; the README must say so next to the number.
4. `card-reported` means it is on a model card and nothing else; the README may quote it only with that word.
5. `withdrawn` means it must not appear in any surface until an artefact exists.

## What would move C7 and C8 to evidenced

- C7: the OCI images or their dimensions for the 400-item subset, so the normalised points can be mapped back; or a
  re-run that writes `{"point": [x,y], "coord_space": "image_px", "image_size": [w,h]}` per row.
- C8: the same, for the 1,581 items, plus the zoom-crop parameters per sample.

Both are GPU jobs (`docs/RERUN.md`), not documentation work.
