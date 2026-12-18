[readme.md](https://github.com/user-attachments/files/36566916/readme.md)

# IBD PRJNA398089: Subject-Aware Metagenomics & Machine Learning Pipeline

Reproducible, subject-aware computational pipeline analyzing longitudinal stool metagenomes from **PRJNA398089 (HMP2 / IBDMDB)** across Crohn's disease (CD), ulcerative colitis (UC), and Healthy controls.

This repository accompanies the manuscript *"Subject-Aware Multi-Task Machine Learning and One Health Evaluation of IBD Metagenomes (PRJNA398089): A Conservative Benchmark"* (submitted to the *Discover Molecules* One Health / Biotics collection).

---

## Key Summary (Subject-Level Benchmark)

- **Cohorts (QC-filtered intersection):**
  - `QC1_AllReads`: **1,296 samples** across **106 subjects** (metadata contains 1,338 entries prior to QC/profile intersection).
  - `QC1_Min1MReads`: **1,257 samples** across **106 subjects**.
- **Differential Abundance (Primary: Subject-Level Mann–Whitney + BH FDR):**
  - **Taxa:** **25 / 122** FDR-significant (22 higher and 3 lower in IBD, including lower *Roseburia hominis*, *Ruminococcus torques*, and *Firmicutes* bacterium CAG 83). Sample-level testing yields 87 significant taxa due to repeated-measures pseudoreplication and is reported only as a sensitivity check.
  - **Pathways:** **0 / 358** FDR-significant on subject-level testing (including **0** significant SCFA pathways such as `P108-PWY` and `CENTFERM-PWY`). Sample-level testing yields 187 significant pathways.
- **Subject-Grouped Machine Learning (`StratifiedGroupKFold`):**
  - Preprocessing and scaling are encapsulated inside scikit-learn pipelines to prevent leakage; splits are grouped by `subject`.
  - Evaluated across `baseline` (class-prior `DummyClassifier`), `logreg_l2`, `rf`, and `hgb` with and without covariates (`age`, `sex`, `log10_reads`). Class-prior baselines remain competitive on imbalanced tasks (e.g., `IBD_vs_Healthy`).
- **Exploratory Feature Stability (`CD_vs_UC`):**
  - L1 stability selection (`threshold=1e-8`, max 25 features per fold) identifies 3 features at stability ratio `1.0` (*Alistipes indistinctus*, *Lawsonibacter asaccharolyticus*, *Odoribacter splanchnicus*) and 4 at `0.8`. Reported as exploratory rather than validated biomarkers.
- **BugSigDB Genus-Level Concordance (Subject-Level):**
  - Computed from `diff_taxa_IBD_vs_Healthy_subjectlevel.csv` against `bugsigdb_full_dump.csv` (loaded with `comment="#"` / `skiprows=1` fallback to skip the leading metadata header).
  - **Human (FDR-significant, `q < 0.05`):** **15.8% (3 / 19)**
  - **Human (all rows):** **40.7% (37 / 91)**
  - **Animal:** **0.0% (0 / 2)**

---

## Stage Map (`IBD_pipeline.ipynb`)

| # | Stage | Description |
|---|---|---|
| 0 | Setup | Install packages and decompress HMP2 `.gz` tables |
| 1 | Configuration | Centralized paths and thresholds (`CFG`) |
| 2 | Metadata | Harmonize `SraRunTable.csv` and map profile IDs to SRA runs |
| 3 | Profiles + CLR | Load MetaPhlAn (`s__`) and HUMAnN pathways, prevalence filter (`>=10%`), CLR transform |
| 4 | Statistical Testing | Mann–Whitney + BH FDR (sample-level sensitivity & **subject-level primary**) |
| 5 | Machine Learning | Subject-grouped `StratifiedGroupKFold` (`baseline`, `logreg_l2`, `rf`, `hgb`) |
| 6 | Feature Stability | L1 stability selection on `CD_vs_UC` |
| 7 | SCFA View | Regex-based SCFA pathway subset (`scfa_pathways_matched.csv`) |
| 8 | BugSigDB | Subject-level genus concordance (`bugsigdb_concordance_subjectlevel.csv`) |
| 9 | CARD & Docking | Optional cohort `rgi bwt`, local control-only RGI verification, Zhang et al. (2024) benchmark & optional `7KBG` docking summary |
| 10–13 | Demo, Runner & Figures | Synthetic smoke test, `run_pipeline()`, and 300-dpi figure generation (`00`–`06`) |

---

## Scope Boundaries (Stage 9)

Stage 9 explicitly separates three distinct evidence layers so they are never conflated:

1. **Cohort-wide `rgi bwt` (optional):** Executed only when `card_rgi_bwt/` containing `<Run>.gene_mapping_data.txt` files is present.
2. **Local RGI/CARD control-only verification:** Software readiness check (smoke test, wild-type negative control `gyrA_salty.fasta`, and in-silico positive control `gyrA_salty_S83F_D87G.fasta`); exported to `Results/rgi_verification_summary_export.csv`.
3. **External literature benchmark:** Zhang et al. (2024), *Front. Microbiol.* 15:1382332 (`doi:10.3389/fmicb.2024.1382332`), summarizing 90 longitudinal samples from 30 antibiotic-treated IBD patients in PRJNA398089 (1,147 CARD ARGs, 28 drug classes, 12 resistance mechanisms); exported to `Results/zhang2024_benchmark.json`.
4. **Molecular docking (`7KBG`, optional):** AutoDock Vina summary exported to `Results/docking_7kbg_summary.csv` with explicit `source_status` tracking.

---

## Quick Start

1. Open `IBD_pipeline.ipynb` in Google Colab or Jupyter.
2. Place `SraRunTable.csv`, `taxonomic_profiles_3.tsv(.gz)`, and `pathabundances_3.tsv(.gz)` alongside the notebook.
3. Confirm `CFG["DEMO"] = False` for the real analysis (use `True` only for synthetic smoke tests).
4. Run all cells (**Stage 0 → Stage 13**). All tables are written to `results/` and 300-dpi PNG figures (`00`–`06`) to `figures/`.

## Key Outputs

- `Results/cohort_sizes.csv`
- `Results/performance_folds.csv` and `Results/performance_summary.csv`
- `Results/diff_taxa_IBD_vs_Healthy_subjectlevel.csv`
- `Results/diff_pathways_IBD_vs_Healthy_subjectlevel.csv`
- `Results/diff_SCFA_pathways_subjectlevel.csv`
- `Results/feature_stability_CD_vs_UC.csv`
- `Results/bugsigdb_concordance_subjectlevel.csv`
- `Results/rgi_verification_summary_export.csv`, `Results/zhang2024_benchmark.json`, `Results/docking_7kbg_summary.csv`
- `Figures/00_workflow_overview.png` through `Figures/06_top_models_and_scfa_pathways.png`

## License

This repository is licensed under the MIT License. See `LICENSE` for details.
