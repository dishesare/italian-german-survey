# Italian-German inflation relief survey

FSS group project (Bocconi, 2026/27): conjoint survey experiment on inflation relief packages, Germany vs Italy. This repo contains the R code only. The survey data are not included.

## Files

- `01_import_clean.qmd`: reads the Qualtrics CSV exports, applies the exclusion rules, cleans the data and writes it to `data/clean/`.
- `02_analysis_clean.qmd`: conjoint analysis (marginal means, AMCEs, subgroup tests); writes tables to `output/tables/` and figures to `output/figures/`.

## How to run

1. Put the Qualtrics exports in `data/raw/` (values) and `data/raw/labels/` (labels).
2. Create the folders `data/clean/`, `output/tables/` and `output/figures/`.
3. Render `01_import_clean.qmd`, then `02_analysis_clean.qmd`.

R packages: tidyverse, qualtRics, cregg, sandwich, lmtest, patchwork.
