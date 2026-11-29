# Reproducibility package — "Topology-Aware Strong-Lens Detection in Euclid DR1"

Versioned reproducibility snapshot (release **v1.0** of this repository).
This directory contains the materials needed to verify every quantitative claim
in the manuscript **without network access, without a GPU, and without the
training data or trained weights**. It is kept small (≈ 25 MB): no images, no
model checkpoints and no Euclid data products are stored in the repository
tree. The trained weights of all 21 runs are provided separately as
`weights.tar.gz` attached to release v1.0 (see "Trained weights" below).
Euclid data products remain available from the Euclid Science Archive and are
not needed to check the paper's numbers.

`MANIFEST.sha256` contains a sha256 checksum for every file in this snapshot:

```bash
sha256sum -c MANIFEST.sha256
```

## How to verify (no GPU, ~1 second)

```bash
tar -xzf reproducibility.tar.gz && cd reproducibility
python3 verify_paper.py
```

This prints `[OK]` / `[!!]` for each figure: RecA of all seven variants, the
paired RecA difference (−0.048 at the val threshold; −0.005 at the test
threshold), C(1–2″) for the training emulator, C′ for the second parametric
emulator, the eight one-factor numbers, the X-test pass counts (full 38/38/28,
baseline 38/46/36 of 247), the three paired-bootstrap differences, and the
host-clustered bootstrap, the paired host-cluster interval of the C′ ordering
inversion, and the threshold-refitting uncertainties. It also verifies the
dataset split against Table 1 (X val/test 221/247, A val/test 654/630, zero
sky-cell overlap between the X validation and test pools) and the training
records: the original logs (all 21 runs reach epoch 20/20 and exit rc=0;
20 epochs × 120 steps = 2,400 steps), the complete per-epoch rerun record
(sec. 12: all 20 epochs present for every run in `rerun_logs/`), and the
run-by-run comparison `rerun_metrics_compare.json` (6 deterministic runs
reproduced exactly; 15 stochastic runs within run-to-run scatter). Every line
shows the recomputed value, the manuscript value, and
the underlying per-seed numbers. It ends with `ALL CHECKS PASS`.

A referee checklist is printed at the top of the output, mapping the sections
of the verification to the manuscript items usually asked for: data split
(sec. 10 → Table 1), 2,400-step training records (sec. 11 → `grid_gpu*.log`,
`rerun_logs/`), Tables 3–5 (sec. 3, sec. 1/2/6, sec. 4), and the bootstrap
results (sec. 7/8/9). `verification_output.txt` is the output of the last run.

## What is here (item-by-item mapping to the paper's Data Availability)

| Paper item | Where |
|---|---|
| (i) source code + exact configuration | `topolens.py` (single-file model/training/eval/injectors), `run_grid.py`, `run_grid_gpu.py` |
| (ii) per-run summaries (21 runs) | `runs/<variant>_s<seed>.json` |
| (ii) per-object scores (all 21 runs) | `runs/<variant>_s<seed>_scores.json` (A-test, X-test, C), `_scores2.json` (adds X-val) |
| (ii) sky-cell split + index | `index.csv` (17,663 systems: id, grade, coords, θ_E, sky cell, split) |
| (iii) emulators + per-seed outputs | `curve.py`, `curve2.py`, `curve3.py`, `curve_driver.py`, `runs/*_curve*.json`, `runs/*_sim3_*.json` |
| (iv) box-label construction | `topolens.py` (analytic box construction, paper §Model) |
| (v) trained weights, 21 runs | **release asset `weights.tar.gz`** (not in the tree) |
| (vi) bootstrap / robustness scripts + inputs | `paired_boot.py` + `runs/paired_boot.json`, `round8_analysis.py` + `runs/round8.json`, `comp12_cluster.py` + `runs/comp12_cluster.json`, `val_recompute.py` + `runs/val_*.json`, `xstats.py` + `runs/xstats.json`, `val_recA_all.py` + `runs/val_recA_all.json` |
| (vii) self-tests | `selftest.py`, `runs/*_selftest.json` |
| (viii) candidate materials (§ Pilot) | `candidates/` — see below |

### `candidates/`

- `shortlist.csv` — the 48-candidate shortlist (grade, rank, ECLIPSE uid, RA,
  Dec, heuristic score)
- `candidates_48_detail.csv` — per-candidate detail (expert/ensemble/net
  scores, tile, mer id, coverage across catalogues, published hits)
- `scores_all.csv` — heuristic scores for all graded objects
- `spectra_check_7.json`, `nisp_spectra_check_7_summary.csv` — NISP
  slitless-spectroscopy query results for the seven high-priority candidates
- `lit_crossmatch_result.json` — per-candidate matches against the 21
  published catalogues; `lit_cands48.json` — literature-candidate metadata
- `cats/` — the 21 published catalogue files used in the cross-match
- `scripts/` — the NISP query, catalogue fetch, cross-match and coverage
  scripts (`nisp_desi_spec_check.py`, `analyze_spec7.py`, `fetch_cat.py`,
  `batch_fetch_cats.py`, `vizier_cats.py`, `vizier_wide.py`,
  `coverage_check.py`)

## Training logs: disclosure and complete record

**Limitation of the original record.** The original training stdout was
captured by a wrapper that retained only the tail of each run's output
(`run_grid_gpu.py` stores `r.stdout[-600:]` per run). The archived original
logs (`grid_gpu*.log`, `valrec_g*.log`) therefore record the final epochs and
the summaries of all 21 runs (every run ends at ep 20/20 with rc=0) but are
**missing early-epoch lines**. We state this limitation explicitly rather
than claim a complete original stdout record.

**Complete record (unbuffered re-run).** To provide a complete, auditable
per-epoch record, the full 21-run grid was re-executed on 2026-11-29 with
identical seeds, code and configuration and with unbuffered logging
(`python3 -u`, one log file per run):

```
rerun_logs/rr_<variant>_s<seed>_train.log   per-epoch training lines (20 epochs x 120 steps)
rerun_logs/rr_<variant>_s<seed>_eval.log    evaluation output
rerun_runs/<variant>_s<seed>.json          the re-run's 21 evaluation summaries
rerun_metrics_compare.json                  per-run diffs and 3-seed mean deviations
rerun_consistency.txt / .json               per-variant, per-metric original vs re-run,
                                            with seed standard deviations (paper Table 7)
make_rerun_consistency.py                   regenerates the two consistency files
```

Outcome: the re-run reproduced **exactly** the six runs whose training is
deterministic on this hardware (`single`, `no_topo`: identical summaries,
byte-identical checkpoints). The five injection-trained variants involve
stochastic augmentation whose randomness is not fully pinned by the seed, so
their re-runs differ at the run-to-run level. Rather than hide the differences
behind one bound, `rerun_consistency.txt` gives, for every variant and metric,
the original three-seed mean, the re-run mean, their difference, and the seed
standard deviation. For the threshold-independent AUC the largest shift is
+0.0058 (w/o orientation+curvature), 1.27x that model's seed scatter; all other
AUC shifts are below 0.4x scatter. Across all variant/metric pairs the largest
mean difference is 0.027 (pooled AP), and a few secondary thresholded metrics
exceed one seed scatter (up to 2.1x for R@1000 of the w/o-orientation+curvature
variant). The headline full-vs-single AUC difference of +0.002 +/- 0.012 becomes
+0.000 +/- 0.016 in the re-run: still unresolved, so the central conclusion is
unchanged. Only near-tied variants swap order; the clear separations (no_syn
leading, gray/no_topo trailing) are preserved. The released weights remain the
original ones, and every released per-object score file was computed from them.
The re-run logs document the complete training procedure; for the fifteen
stochastic runs they are a record of the procedure rather than of the original
trajectories.

## Trained weights (release asset)

`weights.tar.gz` (≈ 230 MB) is attached to release v1.0 and contains the
21 checkpoints `runs/<variant>_s<seed>.pt` of the original runs, from which
every released per-object score file was computed.

```
sha256(weights.tar.gz) = ff748a08f5e7324021f66163ae5d47b0468a48516d8daffac1ca85acac901aec
```

## Regenerate from scratch (GPU, optional)

Set `TOPOLENS_RES` to a directory containing `index.csv` and `images.npy`, then:

```bash
python3 run_grid_gpu.py          # train/evaluate the 21 configurations
python3 agg.py                   # Table 2 / Table 3 metrics
python3 paired_boot.py           # paired bootstrap CIs
python3 curve_driver.py          # training-emulator completeness curves
python3 val_recompute.py         # val-threshold recomputation (Table 4 / Fig 3)
python3 val_recA_all.py          # RecA at val and test thresholds, all variants
python3 agg_val.py               # aggregate val recomputation -> fig_curves_val.json
python3 xstats.py                # X score distributions / pass counts
python3 comp12_cluster.py        # host-clustered bootstrap of C'(1-2")
python3 round8_analysis.py       # paired C' cluster bootstrap + threshold-refit
```

The exact configuration of every run is in the arguments at the top of the
launch scripts and in the printed log headers; each run trains for 20 epochs
of 120 steps (2,400 steps total).

## Note on paths

Paths inside the recorded training logs have been sanitised to `/home/USER/`
(the logs were produced on the authors' training server). This does not affect
any number verified by `verify_paper.py`.
