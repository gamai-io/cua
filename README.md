# CUA — click-level GUI grounding, with a reproducible 85.71 % on ScreenSpot-Pro

Our best measured result in this portfolio, and the only one in the whole line that a stranger can recompute in
one command from shipped data: **1,355 of 1,581** ScreenSpot-Pro items, **85.71 % element-hit**, zero parse
errors, text **92.9 %**, icons **74.0 %**.

This repository is the evidence locker and the model index for that result. It is not an agent: it predicts one
point on one screenshot for one instruction.

## The number

| claim | value | source | how it was checked |
|---|---|---|---|
| **C1** element-hit, ScreenSpot-Pro, all 1,581 | **85.71 %** (1,355/1,581) | `predictions_v7.json`, `RESULTS.md` | `python3 tools/score.py predictions_v7.json` recomputes point-in-box for every row and compares it with the stored `correct` flag: **1,581/1,581 agree** |
| C2 text targets | **92.9 %** (908/977) | same | `--by ui_type` |
| C3 icon targets | **74.0 %** (447/604) | same | `--by ui_type` |
| C4 parse errors | **0** | same (every row has numeric `x`,`y`) | the scorer rejects a non-numeric point |

```bash
git clone https://github.com/gamai-io/cua && cd cua
python3 tools/score.py predictions_v7.json          # → n=1581  element-hit 1355/1581 = 85.71%
```

That is the whole claim chain: a README number, a predictions file, and a 108-line stdlib scorer. Change any one
of the three and the others stop agreeing.

## What the cascade is

Three models are composed per screenshot; each row in `predictions_v7.json` records which branch produced the
point (`source`), so the composition is auditable per item:

| branch | rows | what it is |
|---|---|---|
| `27b_crops_agree` | 834 | 27B model, two crops agree |
| `32b_crops_agree` | 331 | 32B UI-specialised model, two crops agree |
| `som_agrees_32b` | 282 | set-of-marks candidates, agreement with 32B |
| `kv8b_fallback` | 100 | 8B KV-Ground fallback |
| `som_pace_dip` | 34 | set-of-marks, disagreement resolution |

The router sees the screenshot, an OCR pass and each branch's agreement signal. It never sees the ground-truth
box, the app name or the split label; `predictions_v7.json` contains both the chosen point and its provenance, so
a reader can re-route offline.

## Measured, with the caveats attached

| measurement | result | artefact | caveat |
|---|---|---|---|
| ScreenSpot-Pro, full set | **85.71 %** (1,355/1,581) | `predictions_v7.json` | thresholds tuned on this benchmark; not a held-out number |
| real desktop, GAMA-style tasks | **36/40 = 90 %**, JSON 100 %, p50 **5.44 s** / p95 8.06 s | `BH-Language-AI/cua-bench-2026-11` (`cua_40_contabo.json`) | n=40, one Linux/Chrome screen, pseudo-ground-truth (boxes expanded by hand), latency at **2 MP**, not 4 MP |
| 8B single-shot, 593-item dev shard | **65.8 %**, 70.8 % with cascade zoom | model card (`lumi-vl-8b-cua`) | card-reported; the 400-item subset run (64.5 %) is kept in `recorded/` because it cannot be rescored |
| 27B, full set | **71.73 %** (no zoom) / **78.05 %** (+50 % zoom) | `predictions/sspro_27b_nozoom.jsonl`, `predictions/sspro_27b_zoom50.jsonl` | **evidenced** — 1,581 rows each, `tools/score.py` recomputes both (text 83.01/87.10, icon 53.48/63.41) |
| Baselines (five models, full set) | Indeed-32B **82.61 %**, GUI-Owl-1.5-32B **81.09 %**, Indeed-8B **80.33 %**, KV-Ground-8B **80.20 %**, Qwen3.5-27B **77.48 %** | `predictions/sspro_*.jsonl` (one file per model, 1,581 rows each) | **evidenced** — same harness, same protocol as ours, every row re-scorable |

Two numbers were withdrawn from our site and older cards on 2026-12-01: 27B at 67.9 %/74.5 % (stale, and it
understates the model — the card says 71.73/78.05, which the site now shows) and a cascade figure of 83.18 % (no
artefact, no definition). If you find either one still on a page, it is a stale copy: the table above is the one
with a file behind it.

## Models

| model | what it is | notable measurement | where |
|---|---|---|---|
| `BH-Language-AI/gama-cascade-sspro` | the composition above, as a report + predictions | **85.71 %** on 1,581 | HF |
| `BH-Language-AI/lumi-vl-27b-cua` | 27B GUI-grounding fine-tune | 71.73 % / 78.05 % (card) | HF |
| `BH-Language-AI/lumi-vl-8b-cua` | 8B fine-tune (base `Qwen3.5-9B`; the "8b" in the name is historical) | 64.5 % on 400 items | HF |
| `BH-Language-AI/bh-vision-1-8b` | Bosnian document VLM | 58.6 % on 87 real docs | HF |

One page with all five models and the status of each number: [`docs/MODELS.md`](docs/MODELS.md).

## What this does not do

- **Not a held-out number.** Thresholds were tuned on ScreenSpot-Pro; treat 85.71 % as the best-case configuration,
  not as an estimate on unseen apps.
- **Not an agent.** One instruction, one static screenshot, one click. No planning, no verification of the
  consequence, no retry, no keyboard, no drag/drop or scroll-to-find.
- **No OCR fallback for custom widgets.** Canvas apps, games and CAD surfaces expose no accessibility tree; the
  model fails there quietly. The per-app table is where that shows (`fruitloops` 63 %, `macos_common` 71 %).
- **No multi-monitor or fractional-DPI support.** Coordinates are in the screenshot's own pixel grid; a 125/150 %
  Windows scale applied after capture is untested.
- **Baselines are now evidenced, with one correction.** The five-model table (Indeed-32B 82.61 %, GUI-Owl-1.5-32B
  **81.09 %**, Indeed-8B 80.33 %, KV-Ground-8B 80.20 %, Qwen3.5-27B 77.48 %) has one per-item file per model in
  `predictions/`, each 1,581 rows, each re-scorable with `tools/score.py`. The GUI-Owl figure was **80.86 %** in the
  old table and is **81.09 %** here; the old value was an aggregate with no file behind it and is withdrawn. A
  parse failure (GUI-Owl, 1 of 1,581) is stored as `x=-1, y=-1` with `parse_ok: false`, so it counts as a miss.
- **Licence of one component.** KV-Ground is CC-BY-NC-SA; the composition is a report, not a redistributable
  product.


## Claim status

`CLAIMS.md` lists every number with its status: **evidenced** (rescored here), **as-recorded** (file exists, cannot be
recomputed from it), **card-reported** (model card only) or **withdrawn**. Today: C1–C4 and **C8–C9 are evidenced**,
C5–C6 are read from the recorded file, C7 is as-recorded. The five-model baseline table and the 27B no-zoom/zoom pair
were moved from *card-reported*/*withdrawn* to *evidenced* on 2026-12-01, when the per-item outputs were published
here under `predictions/`.

## Reproduce the scoring

```bash
python3 tools/score.py predictions_v7.json                 # overall, text/icon
python3 tools/score.py predictions_v7.json --by application --min-n 30
python3 tools/score.py predictions_v7.json --json out.json
```

`tools/score.py` is stdlib-only and refuses to print a rate below `--min-n` (it prints `n too small`), because a
per-app percentage on 4 items is not a fact.

## Cite

```
gamai-io/cua (2026-12-01). CUA: click-level GUI grounding, 1,355/1,581 on ScreenSpot-Pro.
https://github.com/gamai-io/cua
```

Licence: Apache-2.0 for the code and this text. Model weights keep their own licences (see the model cards); the
ScreenSpot-Pro annotations belong to their authors and are not redistributed here — only our predictions.
