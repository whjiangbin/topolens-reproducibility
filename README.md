# Reproducibility package — "Topology-Aware Strong-Lens Detection in Euclid DR1"

Versioned reproducibility snapshot (release **v1.1** of this repository, the
corrected-label-shift implementation that all numbers in the current manuscript
use). This directory contains the materials needed to verify every quantitative
claim **without network access, without a GPU, and without the training data or
trained weights**. It is kept small (≈ 30 MB): no images, no model checkpoints
and no Euclid data products are stored in the repository tree. The trained
weights of all 24 runs are provided separately as `weights.tar.gz` attached to
release v1.1 (see "Trained weights"). Euclid data products remain available from
the Euclid Science Archive and are not needed to check the paper's numbers.

`MANIFEST.sha256` contains a sha256 checksum for every file in this snapshot:

```bash
sha256sum -c MANIFEST.sha256
```

## How to verify (no GPU, ~1 second)

```bash
tar -xzf reproducibility.tar.gz && cd reproducibility
python3 verify_paper_v11.py
```

This re-derives and checks `[OK]` / `[!!]` against the manuscript for: the
threshold-free AUC / AP / R@1e3 of all eight variants, RecA at the
validation-calibrated threshold, the paired RecA difference (−0.048 at the val
threshold; +0.013 at the test threshold), C(1–2″) for both emulators, the eight
one-factor numbers, the X-test pass counts (full 31/32/28, baseline 38/46/36 of
247), the three paired-bootstrap differences, the matched-architecture injection
control (CNN 0.894 with vs 0.815 without injection), the host-clustered
bootstrap, the paired host-cluster interval of the C′ ordering inversion, and
the threshold-refitting uncertainties. It also verifies the dataset split
against Table 1 (X val/test 221/247, A val/test 654/630, zero sky-cell overlap)
and the complete training record (all 24 runs reach epoch 20/20). Every line
shows the recomputed value, the manuscript value and the underlying per-seed
numbers. It ends with `ALL CHECKS PASS`. `verify_paper.py` performs the same role
for the archived **v1.0** numbers; `verification_output.txt` is the saved output
of `verify_paper_v11.py`.

## What is here (item-by-item mapping to the paper's Data Availability)

| Paper item | Where |
|---|---|
| (i) source code + exact configuration | `topolens.py` (single-file model/training/eval/injectors), `run_grid.py`, `run_grid_gpu.py`, `worker.sh` |
| (ii) per-run summaries (24 runs) | `rerun_runs_v11/<variant>_s<seed>.json` |
| (ii) per-object scores (all 24 runs) | `rerun_runs_v11/<variant>_s<seed>_scores.json` (A-test, X-test, C), `_scores2.json` (adds X-val) |
| (ii) sky-cell split + index | `index.csv` (17,663 systems: id, grade, coords, θ_E, sky cell, split) |
| (iii) emulators + per-seed outputs | `curve.py`, `curve2.py`, `curve3.py`, `curve_driver.py`, `rerun_runs_v11/*_sim3_*.json`, `rerun_runs_v11/val_*.json` |
| (iv) box-label construction | `topolens.py` (analytic box construction, paper §Model) |
| (v) trained weights, 24 runs | **release asset `weights.tar.gz`** (not in the tree) |
| (vi) bootstrap / robustness scripts + inputs | `paired_boot.py` + `rerun_runs_v11/paired_boot.json`, `round8_analysis.py` + `round8.json`, `comp12_cluster.py` + `comp12_cluster.json`, `val_recompute.py` + `val_*.json`, `xstats.py` + `runs/xstats.json`, `val_recA_all.py` + `rerun_runs_v11/val_recA_all.json`, `round4_analysis.py` + `round4_analysis.json` |
| (vii) self-tests | `selftest.py`, `runs/*_selftest.json` |
| (viii) candidate materials (§ Pilot) | `candidates/` — see below |
| v1.0 archived results | `runs/` (original v1.0 per-seed files), `rerun_logs/`, `rerun_runs/`, `rerun_consistency.*`, `rerun_metrics_compare.json`, `make_rerun_consistency.py`, `verify_paper.py` |

### `candidates/`

- `shortlist.csv` — the 48-candidate shortlist (grade, rank, ECLIPSE uid, RA, Dec, heuristic score)
- `candidates_48_detail.csv` — per-candidate detail (expert/ensemble/net scores, tile, mer id, coverage across catalogues, published hits)
- `scores_all.csv` — heuristic scores for all graded objects
- `spectra_check_7.json`, `nisp_spectra_check_7_summary.csv` — NISP slitless-spectroscopy query results for the seven high-priority candidates
- `lit_crossmatch_result.json` — per-candidate matches against the 21 published catalogues; `lit_cands48.json` — literature-candidate metadata
- `cats/` — the 21 published catalogue files used in the cross-match
- `scripts/` — the NISP query, catalogue fetch, cross-match and coverage scripts

## Disclosed implementation defect and corrected re-run

The training code first released with the original submission (**v1.0**) had a
label-shift defect: the random-translation augmentation moved the image and the
proxy box but left the arc-target maps (mask, orientation components, curvature
map) untranslated, so a shifted injected-arc sample could carry targets
displaced by up to 6 pixels (0.6″) relative to the image — larger than the 0.4″
sampling of those maps. Only the injection-trained variants were affected;
`single` and `no_topo` carry no arc-target maps and are bit-identical between
v1.0 and v1.1 (same checkpoints, same scores).

Release **v1.1** applies the offset to the image, the box and every target map,
and re-ran the full grid with identical seeds and configuration. The corrected
code is the code released here; all numbers in the current manuscript come from
it. `rerun_runs_v11/` holds the 24 corrected runs; the v1.0 results, weights and
per-object scores are retained under `runs/` and in the v1.0 release for audit.
`make_v11_summary.py` regenerates `v11_summary.txt` / `v11_summary.json`, the
per-variant/per-metric v1.0-vs-v1.1 comparison (paper's `tab:rerun`): the
deterministic variants are bit-identical, and correcting the labels raises the
AUC of the injected variants by +0.008 to +0.015. The headline full-vs-single
AUC comparison is +0.015 ± 0.021 in v1.1 (paired CI [−0.009, +0.037]) — still
unresolved. The v1.1 also adds the matched-architecture `single_no_syn` control
(CNN without injection, AUC 0.894), which isolates the ranking cost of injection
(paired ΔAUC −0.078, CI [−0.101, −0.056]).

`v11_*_train.log` / `v11_*_eval.log` (24 runs) are the complete unbuffered
per-epoch records of the corrected re-run. The original v1.0 logs
(`grid_gpu*.log`) retained only the final epochs; the 2,400-step budget is fixed
in the configuration (20 epochs × 120 steps) and every run ends at ep 20/20.

## Trained weights (release asset)

`weights.tar.gz` (≈ 260 MB) is attached to release v1.1 and contains the 24
checkpoints of the corrected runs, from which every released v1.1 per-object
score file was computed. Its sha256 is given in the release notes.

## Regenerate from scratch (GPU, optional)

Set `TOPOLENS_RES` to a directory containing `index.csv` and `images.npy`, then:

```bash
python3 run_grid_gpu.py          # train/evaluate the 24 configurations (v1.1 code)
python3 agg.py                   # Table 2 / Table 3 metrics
python3 paired_boot.py           # paired bootstrap CIs (full/single/no-injection control)
python3 curve_driver.py          # training-emulator completeness curves
python3 val_recompute.py         # val-threshold recomputation (Table 4 / Fig 3)
python3 val_recA_all.py          # RecA at val and test thresholds, all variants
python3 agg_val.py               # aggregate val recomputation -> fig_curves_val.json
python3 xstats.py                # X score distributions / pass counts
python3 comp12_cluster.py        # host-clustered bootstrap of C'(1-2")
python3 round8_analysis.py       # paired C' cluster bootstrap + threshold-refit
python3 round4_analysis.py       # cell-level cluster bootstrap of dAP
python3 make_v11_summary.py      # v1.0-vs-v1.1 consistency (paper tab:rerun)
```

The exact configuration of every run is in the arguments at the top of the
launch scripts and in the printed log headers; each run trains for 20 epochs of
120 steps (2,400 steps total).

## Note on paths

Paths inside the recorded training logs have been sanitised to `/home/USER/`
(the logs were produced on the authors' training server). This does not affect
any number verified by `verify_paper_v11.py`.
