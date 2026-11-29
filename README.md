# Reproducibility package — "Topology-Aware Strong-Lens Detection in Euclid DR1"

Anonymous review copy. This directory contains the materials needed to verify
every quantitative claim in the manuscript **without network access, without a
GPU, and without the training data or trained weights**. It is deliberately kept
small (≈ 8 MB): no images, no model checkpoints, no Euclid data products are
included. Those remain available from the Euclid Science Archive and are not
needed to check the paper's numbers.

## What is here

```
verify_paper.py        <- RUN THIS FIRST. Re-derives every number in the paper
                          from runs/*.json and checks it against the value
                          printed in the manuscript. Requires only numpy.
runs/                  <- 121 raw per-run JSON result files written at run time
  val_<variant>_s<seed>.json   (21 files) val-threshold recomputation:
                          thresholds, completeness curves C(theta_E), C(SNR),
                          C(1-2"), second-emulator C', one-factor sim3
  val_recA_all.json     per-seed RecA at val and test thresholds, all 7 variants
  xstats.json           X val/test counts, per-seed pass counts, score quantiles, KS
  comp12_cluster.json   host-clustered bootstrap of C'(1-2"), PSF peak ratio
  round8.json           paired host-cluster bootstrap of C'(full)-C'(single)
                        (fixed and refitted thresholds) + validation-threshold
                        refitting uncertainty of RecA and the X-test pass rate
  paired_boot.json      paired bootstrap dAUC / dAP / dR@1000 + CIs
  fig_curves_val.json   aggregation behind Figure 3 (val and test protocols)
  channel_stats.json    luminance/channel statistics of blue vs grey arcs
  <variant>_s<seed>.json, *_scores*.json, *_curve*.json, *_selftest.json,
  *_sim3_*.json         original per-seed metric / score / curve / self-test files
*.py                   <- full source: training, evaluation, emulators, statistics
  topolens.py           single-file model + training + evaluation + injectors
  run_grid.py, run_grid_gpu.py   launch the 21 runs (20 epochs x 120 steps)
  curve.py, curve2.py, curve3.py completeness: training emulator / second
                          parametric emulator / one-factor decomposition
  val_recompute.py, val_recA_all.py, agg_val.py, fig_curves_val.py
                        val-threshold recomputation and aggregation
  xstats.py, comp12_cluster.py, paired_boot.py, chan_stats.py, selftest.py
                        the statistical checks quoted in the paper
  round8_analysis.py    paired C' cluster bootstrap + threshold-refit intervals
grid_gpu*.log           <- training logs, all 21 runs; per-epoch metrics for the
                          final epochs of each run (early lines lost to stdout
                          buffering); every run ends at ep 20/20 with rc=0
valrec_g*.log,
comp12c.log, xstats.log  <- recomputation / bootstrap / score-statistics logs
index.csv               per-object split assignment (ECLIPSE id, grade, coords,
                        Einstein radius, sky cell, split)
```

## Verify the paper's numbers (no GPU, ~1 second)

```bash
cd reproducibility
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
records (all 21 runs reach epoch 20/20 and exit rc=0; 20 epochs × 120 steps =
2,400 steps). Every line shows the
recomputed value, the manuscript
value, and the underlying per-seed numbers. It ends with `ALL CHECKS PASS`.

A referee checklist is printed at the top of the output, mapping the sections
of the verification to the manuscript items usually asked for: data split
(sec. 10 → Table 1), 2,400-step training records (sec. 11 → `grid_gpu*.log`),
Tables 3–5 (sec. 3, sec. 1/2/6, sec. 4), and the bootstrap results
(sec. 7/8/9). `verification_output.txt` is the output of the last run.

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

`run_grid.py` records every loss term for every epoch (20 epochs × 120 steps)
of all 21 runs; the exact configuration is in `run_config.json`-equivalent
arguments at the top of the launch scripts and in the printed log headers.

## Anonymisation

All author names, affiliations, and e-mail addresses have been removed. Paths in
the logs have been sanitised to `/home/USER/`. The repository is hosted
anonymously for the review period and will be made public under the authors'
names (with a versioned DOI) upon acceptance.
