# Subject-Aware Multi-Task Machine Learning and One Health Analysis of IBD Metagenomes (PRJNA398089)

A staged, reproducible analysis pipeline for comparing stool metagenomes across **Crohn's disease (CD)**, **ulcerative colitis (UC)**, and **Healthy** controls from **PRJNA398089 (HMP2 / IBDMDB)**[cite: 19]. The workflow integrates subject-aware machine learning, subject-level differential testing, short-chain fatty acid (SCFA) pathway profiling, **BugSigDB** concordance, **CARD / RGI** antimicrobial resistance layers, literature benchmarking, and optional **AutoDock Vina (7KBG)** docking summaries[cite: 19].

## Repository Layout

* `IBD_pipeline.ipynb` (or `IBD_workflow.ipynb` if renamed on upload): main staged Jupyter/Colab notebook (Stages 0–13)[cite: 19, 20]
* `Results/`: exported tables, summaries, and JSON artifacts written from `results/`[cite: 19, 20]
* `Figuers/` (legacy folder name in GitHub; note lowercase `figures/` in notebook defaults): manuscript figures (300-dpi PNGs)[cite: 19, 20]
* `summary/rgi_verification_summary.tsv` *(optional)*: local control-only CARD/RGI verification summary[cite: 19]
* `results.csv` *(optional)*: AutoDock Vina `7KBG` docking summary[cite: 19]
* `card_rgi_bwt/` *(optional)*: per-run `<Run>.gene_mapping_data.txt` files from `rgi bwt`[cite: 19]
* `LICENSE` & `README.md`[cite: 20]

## Required Input Files (Not Committed)

Place these dataset files alongside the notebook when running on real data (`CFG["DEMO"] = False`)[cite: 19]:

* `SraRunTable.csv`
* `taxonomic_profiles_3.tsv` (or `.tsv.gz`, auto-decompressed in Stage 0)
* `pathabundances_3.tsv` (or `.tsv.gz`, auto-decompressed in Stage 0)
* `bugsigdb_full_dump.csv` *(optional; downloaded in Stage 8 if absent)*

## Pipeline Stages

| Stage | Module / Function | Purpose |
|---|---|---|
| 0–1 | Setup & `CFG` | Install dependencies, unpack `.gz` tables, centralize paths and thresholds |
| 2 | Metadata | Harmonize labels (`CD`, `UC`, `Healthy`), subjects, covariates, and token-based SRA ID mapping |
| 3 | Profiles & CLR | Species-level MetaPhlAn (`s__`) and HUMAnN pathway loading, prevalence filtering, CLR transform |
| 4 | Differential Testing | Mann-Whitney + BH FDR at both sample-level and subject-level (`*_subjectlevel.csv`) |
| 5 | Machine Learning | `StratifiedGroupKFold` (grouped by `subject`) with prior baseline, LogReg-L2, RF, and HGB |
| 6 | Feature Stability | L1 stability selection (`threshold=1e-8`) for `CD_vs_UC` |
| 7 | SCFA View | Regex selection of butyrate/propionate pathways (requires manual review, e.g., `ARGDEG-PWY`) |
| 8 | BugSigDB | Host-stratified (human/animal) IBD signature extraction and genus-level concordance |
| 9 | CARD, Benchmark & Docking | Optional cohort `rgi bwt`, local RGI verification, Zhang et al. (2024) benchmark, and `7KBG` docking export |
| 10–13 | Demo, Stages, Figures & Run | Synthetic smoke test (`DEMO=True`; never report), `run_pipeline()`, and figure generation |

## Scope Boundaries for Stage 9 (Avoid Conflating Layers)

Stage 9 explicitly separates three evidence layers[cite: 19]:

1. **Cohort-wide resistome (`card_rgi_bwt/`)**: optional; runs `load_card_matrix()`, `scfa_vs_resistome()`, and CLR differential testing only when `<Run>.gene_mapping_data.txt` files are present[cite: 19].
2. **Local RGI / CARD verification (`summary/rgi_verification_summary.tsv`)**: control-only readiness check (smoke test, wild-type negative control, and in-silico positive control); exported to `results/rgi_verification_summary_export.csv`[cite: 19].
3. **Literature benchmark (`ZHANG_2024_BENCHMARK`)**: external reference from Zhang et al. (2024), *Front. Microbiol.* 15:1382332 (`doi:10.3389/fmicb.2024.1382332`) covering 90 longitudinal samples from 30 antibiotic-treated IBD patients (1,147 CARD ARGs, 28 drug classes, 12 resistance mechanisms, and reported HGT counts: `vanH: 13`, `Hpin_gyrA_FLO: 10`, `cmeA: 8`, `Mtub_murA_FOF: 8`); exported to `results/zhang2024_benchmark.json` without re-executing raw reads[cite: 19].
4. **Molecular docking (`results.csv`)**: optional AutoDock Vina `7KBG` summary; exported to `results/docking_7kbg_summary.csv` with `loaded_from_file` if present or `placeholder_not_executed` otherwise[cite: 19].

## Quick Start

1. Open `IBD_pipeline.ipynb` in Jupyter or Google Colab[cite: 19, 20].
2. Confirm `CFG["DEMO"] = False` for real analysis (`DEMO = True` is strictly for code smoke tests)[cite: 19].
3. Run Stage 13 (`run_pipeline(CFG)` and `make_figures(R, CFG)`)[cite: 19].
4. Sync generated tables from `results/` into `Results/` (and figures as needed) before updating manuscript claims[cite: 19, 20].
