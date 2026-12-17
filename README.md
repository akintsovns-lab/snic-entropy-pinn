# Code and data: Entropy-Based Detection of the SNIC Rest-to-Firing Transition in a Class-I Morris–Lecar Neuron Reconstructed from Sparse Voltage Data by Physics-Informed Neural Networks

**Authors:** Nikolai S. Akintsov (School of Artificial Intelligence and Computer Science, Nantong University, Nantong 226019, China) and Vladislav S. Igumnov (School of Physics, Harbin Institute of Technology, Nangang District, Harbin 150001, China)
**Contact:** Nikolai S. Akintsov, akintsov777@ntu.edu.cn (corresponding author)
**Journal:** *Entropy* (MDPI), manuscript entropy-4723871. Release v1.0.1.

This package contains the complete source code, configurations, unit tests and processed results of the
article. It benchmarks sample, permutation, weighted permutation and spectral entropy (SampEn, PE, WPE, SpEn)
as detectors of the saddle-node-on-invariant-circle (SNIC) rest-to-firing transition of a class-I Morris–Lecar
neuron, on high-accuracy reference solutions and on voltage traces reconstructed from sparse and noisy samples by
a physics-informed neural network (PINN), cubic splines, an ODE least-squares fit (ODE-LSQ) and a data-only
network. Every number, table and figure of the article and of its Supplementary Materials is produced by the
scripts below from the files in `results/`.

## Directory tree (top level)

```
Supplementary_Code/
├── configs/  (8 files, 9.5 KB)
├── figures/  (17 files, 2.2 MB)
├── results/  (967 files, 7.9 MB)
│   ├── benchmark/  (9 files)
│   ├── entropy/  (343 files)
│   ├── log/  (30 files)
│   ├── metrics/  (252 files)
│   ├── param/  (7 files)
│   ├── pinn/  (312 files)
│   ├── reference/  (1 files)
│   ├── supplementary_tables/  (4 files)
├── src/  (38 files, 180.8 KB)
├── tests/  (5 files, 6.9 KB)
├── .gitignore
├── CITATION.cff
├── DECISIONS.md
├── DIRECTORY_TREE.txt
├── LICENSE
├── LIMITATIONS.md
├── README.md
├── STATE.json
├── requirements.txt
└── run_all.py
```

A complete file listing with sizes is in `DIRECTORY_TREE.txt`.

## Purpose of each folder

| Folder | Purpose |
|---|---|
| `configs/` | Model parameters (Table 1), reference-integration tolerances, sparse-data protocol (rho, eta, masks, seed bases), PINN hyperparameters, detection rule, literature DOIs, and the pre-registered hypotheses H1-H5 (hypotheses.md). |
| `src/` | Python source: Morris-Lecar model, reference solver, continuation and SNIC verification, sparse masks and noise, segment PINN and training, spline/ODE-LSQ/data-only baselines, entropy estimators, metrics, benchmark and statistics, figures, manuscript numbers and supplementary tables. |
| `tests/` | Pytest unit tests of the model equations and parameters, the entropy estimators (against ordpy, antropy and EntropyHub), the sparse-data protocol and the detection rule/Holm correction. |
| `results/` | Processed results (JSON/CSV) of every stage: bifurcation analysis, reference summaries, per-realization metadata and training histories, entropies, reconstruction metrics, benchmark statistics and hypothesis verdicts, paired errors, parametric experiment, run configuration, environment snapshot, logs (log/) and the Markdown Supplementary Tables (supplementary_tables/). |
| `figures/` | Manuscript Figures 1-8 (PDF and 300 dpi PNG) written by src/figures.py. |

## Installation and software requirements

CPU only; the reported runs used a Linux machine with 2 CPU cores and no GPU (`results/environment.json`).

```
python3.14 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
```

Verified environment (unit tests pass): OS Ubuntu 24.04.5 LTS (Linux 6.18 x86_64), Python 3.14.6, NumPy 2.5.4, SciPy 1.18.1, PyTorch 2.15.0 (CPU; no GPU/CUDA used), Numba 0.68.1, Matplotlib 3.11.2, PyYAML 6.0.3, pandas 3.1.0, pytest 9.2.0, antropy 0.2.3, ordpy 1.2.3, EntropyHub 2.0, ruptures 1.1.9, python-docx 1.2.0

`requirements.txt` pins: `numpy==2.5.4`, `scipy==1.18.1`, `torch==2.15.0`, `numba==0.68.1`, `matplotlib==3.11.2`, `PyYAML==6.0.3`, `pandas==3.1.0`, `pytest==9.2.0`, `antropy==0.2.3`, `ordpy==1.2.3`, `EntropyHub==2.0`, `ruptures==1.1.9`, `python-docx==1.2.0`

## Unit tests

```
python3 -m pytest -q tests
```

Expected: 21 tests passed (model equations and parameters, entropy estimators against `ordpy`, `antropy` and
`EntropyHub`, sparse-data protocol, detection rule and Holm correction).

## Reproducing the results

```
python3 run_all.py --quick      # unit tests, bifurcation analysis, benchmark, figures, supplementary tables (minutes)
python3 run_all.py --from 5     # recompute entropies, metrics and benchmark from existing reconstructions (needs the *.npz archives, see below)
python3 run_all.py              # everything, including the reference sweep and all trainings
```

Stages (each is resumable; finished outputs are skipped):

| Output | Command | Writes |
|---|---|---|
| Reference trajectories (292 currents) and checks | `python3 src/stage1_reference.py`, `python3 src/stage1_verify.py`, `python3 src/reference_summary.py` | `results/reference/*.npz`\*, `results/stage1_verification.json`, `results/reference_summary.json` |
| Bifurcation analysis, SNIC criteria (Figure 2, Table S1) | `python3 src/stage2_bifurcation.py` | `results/bifurcation.json`, `results/bifurcation_branch.npz` |
| DOI check of the references | `python3 src/verify_refs.py` | `results/references_verified.json` |
| Sparse data, PINN and baselines | `python3 src/run_baselines.py spline`, `python3 src/run_odelsq_full.py`, `python3 src/run_queue.py` (PINN queue; several workers: `PINN_THREADS=1 python3 src/run_queue.py`), `python3 src/run_param.py` | `results/pinn/<tag>.json` and `<tag>.npz`\*, `results/param/` |
| Entropies and reconstruction metrics | `python3 src/stage5_entropy_ref.py`, `python3 src/evaluate.py`, `python3 src/stage5_entropy_rec.py` | `results/entropy/`, `results/metrics/` |
| Benchmark, statistics, hypotheses H1–H5 (Tables 4–6, S3, S4) | `python3 src/stage6_benchmark.py`, `python3 src/param_summary.py`, `python3 src/snapshot_config.py`, `python3 src/manuscript_numbers.py` | `results/benchmark/`, `results/param/param_summary.json`, `results/run_config.json`, `results/manuscript_numbers.json` |
| Reviewer additions (simple baselines, thresholds) | `python3 src/reviewer_additions.py`, `python3 src/reviewer_baseline_summary.py` | `results/benchmark/reviewer_*.json` |
| Paired errors and Wilcoxon statistics (Table S4) | `python3 src/export_paired_errors.py` | `results/benchmark/paired_errors_wilcoxon.csv`, `results/benchmark/wilcoxon_statistics.json` |
| Figures 1–8 | `python3 src/figures.py` | `figures/fig*.pdf/png` |
| Supplementary Tables S1–S4 (Markdown) | `python3 src/supplementary.py` | `supplementary/` (a copy is in `results/supplementary_tables/`) |

Figure file names: `fig1_pipeline` (Figure 1), `fig2_bifurcation` (Figure 2), `fig4_entropy_curves` (Figure 3),
`fig7_sensitivity` (Figure 4), `fig3_reconstruction` (Figure 5), `fig5_eps_sparsity_noise` (Figure 6),
`fig6_run_stability` (Figure 7), `fig8_parametric` (Figure 8).

\* **Trajectory archives (`*.npz`) are not included** because of the size limit of the supplementary file
(about 300 MB). They are regenerated by the commands above; their sizes and SHA-256 checksums are listed in
`results/large_files_sha256.txt`. All JSON/CSV summaries derived from them are included. Without them,
`src/supplementary.py` skips Figure S1, and `src/evaluate.py`/`src/stage5_entropy_rec.py` need the stage-4
outputs to be regenerated first.

**Expected runtime (2 CPU cores, no GPU):** unit tests about 20 s; `--quick` a few minutes; the stored wall times
of all realizations sum to about 23 CPU-hours per process (PINN 9.1 h, ODE-LSQ 13.5 h, other variants < 1 h;
`results/benchmark/realizations.csv`, column `wall_s`), plus the reference sweep (about 6 min) and the parametric
experiment.

## Seeds

All seeds are deterministic functions of the condition and the realization index (no seed selection; every run
that was performed is reported):

* mask seed for current index *j*: `1000 + 100000·round(100·rho) + 100·rep + j` (`src/train.py`, line 39);
* noise seed (eta > 0): `5000 + 100000·round(100·eta) + 1000·round(100·rho) + 100·rep + j` (`src/train.py`, line 43);
* network initialization seed: `9000 + rep`; Scenario A: `9000 + init` (`src/train.py`, line 77);
* parametric experiment: masks `77000 + 100·seed + j`.

Base values are in `configs/sparse.yaml`.

## Role of the PINN

The PINN solves an inverse problem (reconstruction of V(t) between sparse samples and of the never-observed
recovery variable w(t) with known parameters and current). It is not proposed as a replacement for an ODE integrator.

## Licence and citation

See `LICENSE`. Please cite the article and this package (`CITATION.cff`).
A DOI will be added upon archiving.
