[README.md](https://github.com/user-attachments/files/36491324/README.md)
# Subject-Aware Multi-Task Machine Learning and Sensitivity Analysis of Gut Metagenomes in Inflammatory Bowel Disease (PRJNA398089)

A reproducible computational pipeline for evaluating gut metagenomic signatures in inflammatory bowel disease (**IBD**), including Crohn's disease (**CD**) and ulcerative colitis (**UC**), using **BioProject PRJNA398089** (`1,338` aligned metagenomic samples across `106` unique subjects: `598 CD`, `375 UC`, `365 Healthy`).

## Key Features

- **Cohort & Sensitivity Stratification:** Evaluates `QC1_AllReads` and the sequencing-depth sensitivity cohort (`QC1_Min1MReads`, $\ge 10^6$ reads).
- **Compositional & Multi-View Preprocessing:** Applies prevalence filtering and centered log-ratio (`CLR`) transformation across taxonomic (`TAX__`) and functional pathway (`FUNC__`) profiles, alongside targeted short-chain fatty acid (`SCFA`) pathway analysis.
- **Subject-Aware Cross-Validation:** Uses 5-fold `StratifiedGroupKFold` grouped by `host_subject_id` to prevent longitudinal subject leakage across `IBD_vs_Healthy`, `CD_vs_Healthy`, and `CD_vs_UC`, benchmarking Logistic Regression (`logreg_l2`), Random Forest (`rf`), and HistGradientBoosting (`hgb`) with and without covariates (age, sex, $\log_{10}$ read depth).
- **Statistical Testing, Stability & External Concordance:** Computes Benjamini–Hochberg FDR-adjusted Mann–Whitney U tests ($q < 0.05$), fold-level L1 feature stability (`stability_ratio`), and cross-study signature comparison against **BugSigDB**.

## Repository Structure

- `IBD_pipeline.ipynb`: End-to-end analysis notebook covering data alignment, ecological diversity, multi-task modeling, sensitivity/stability analyses, and figure/table generation.
- `IBD_PRJNA398089_Manuscript.docx`: Manuscript file (*Subject-Aware Multi-Task Machine Learning and Sensitivity Analysis of Gut Metagenomes in Inflammatory Bowel Disease (PRJNA398089)*).

## Data Availability

Raw sequencing and sample metadata are publicly available under **NCBI BioProject PRJNA398089** (HMP2). Large raw/intermediate sequencing files, profile matrices, and generated result artifacts are excluded via `.gitignore`; place local input files in your configured data directory before running `IBD_workflow.ipynb`.

## License

The workflow code and documentation in this repository are released under the **MIT License** (see the `LICENSE` file for full terms). Raw sequencing reads and sample metadata are governed by their respective terms under **NCBI BioProject PRJNA398089** (HMP2).
