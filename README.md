# Italian-German inflation relief survey

FSS group project (Bocconi, 2026/27): conjoint survey experiment on inflation relief packages, Germany vs Italy. This repo contains the R code and the design registry of package proposals. No respondent data are included.

## Files

- `01_import_clean.qmd`: reads the Qualtrics CSV exports, applies the exclusion rules, cleans the data and writes it to `data/clean/`.
- `02_analysis_clean.qmd`: conjoint analysis (marginal means, AMCEs, subgroup tests); writes tables to `output/tables/` and figures to `output/figures/`.
- `main_analysis.qmd`: shared analysis for one selected dataset (human, digital twins or synthetic population), chosen with the `dataset` parameter.
- `sensitivity_analysis.qmd`: shared models and sensitivity analyses across the selected datasets.
- `0_running.qmd`: launcher that renders one of the four notebooks above (see "Analysis notebook launcher").
- `synthetic_packages/FSS_extended_randomized_package_proposals.csv`: registry of randomized package proposals (design metadata, no responses).
- `FSS_ANALYSIS_README.md`: data paths and run details for the three-sample notebooks.
- `LICENSE`: license for the code.

## How to run

1. Put the Qualtrics exports in `data/raw/` (values) and `data/raw/labels/` (labels).
2. Create the folders `data/clean/`, `output/tables/` and `output/figures/`.
3. Render `01_import_clean.qmd`, then `02_analysis_clean.qmd`.

R packages: tidyverse, qualtRics, cregg, sandwich, lmtest, patchwork.

## Analysis notebook launcher

Run `quarto render 0_running.qmd` from the repository root. Set `notebook` to `01_import_clean`, `02_analysis_clean`, `main_analysis`, or `sensitivity_analysis` to launch a specific notebook. For example: `quarto render 0_running.qmd -P notebook:main_analysis -P dataset:digital_twins`. The package-level `run_analysis.qmd` has been replaced by this selector.

The human input defaults to `data/clean/clean_long.csv`, created by `01_import_clean`. Digital-twin and synthetic choice inputs remain local under ignored `data/derived/` paths. Reports are written under ignored `output/`. See `FSS_ANALYSIS_README.md` for data-path and run details.
