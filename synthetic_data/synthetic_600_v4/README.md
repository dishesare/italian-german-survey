# Synthetic 600-profile dataset, v4

This is a synthetic dataset containing 300 profiles for Italy and 300 for Germany, with 24 choices per profile: 14,400 choice tasks and 28,800 alternative rows. No individual human respondent rows are included. The source run used `gpt-6-luna` with medium reasoning effort.

`survey_long_v4_original.csv.gz` is the complete, unchanged v4 source CSV, compressed losslessly. `survey_long_v4_analysis.csv.gz` contains the same rows and columns, with one label harmonized for `main_analysis.qmd`: `Tax surcharge on high earners` becomes `Tax surcharge top 5%` in the `financing` column. There are no other value changes. The model's choice records were checked against all 28,800 alternative rows.

The remaining files describe the source of each survey-shaped answer, the model run and checks against Eurostat and ESS margins. The manifest lists other original run artifacts that are not included in this repository. The compressed original CSV has uncompressed SHA-256 `33509f832e82030a76dad480085513e72280ae925bfed5de4a53c008dda11200`.

## Method and limitations

Both the v4 preference statement and the choice prompts used the expanded synthetic profile, including variables corresponding to pre- and post-choice questions in the human survey. The latter are retrospective cues, not responses observed after the simulated choices, so this is not a prospective prediction. Some survey-specific fields were independently sampled from country-level margins of a 203-person non-probability human sample, not national population statistics. Consent fields are blank. Human respondent records, identifiers and package choices were not included in the model prompts.

Demographic and ESS margins are calibrated separately; their full joint distribution is not population-representative. The equal 300/300 country allocation is not population-proportional. The simulated model outputs are not human survey responses or national preference estimates. Keep synthetic and human observations separate. Use the 16 base tasks for primary analysis and the eight mirrored tasks for repeated-task diagnostics.

## Run with the existing launcher

From the repository root, use the harmonized compressed file as the synthetic input:

```sh
quarto render 0_running.qmd -P notebook:main_analysis -P dataset:synthetic_population -P synthetic_population_path:synthetic_data/synthetic_600_v4/survey_long_v4_analysis.csv.gz
```

The launcher and existing notebooks are unchanged. `readr::read_csv` accepts gzip-compressed CSV files. The dataset was checked against the notebook's required column names and attribute levels, but the complete Quarto render has not been verified. Inspect render logs and `chunk_audit.csv` for skipped or failed analyses.

The repository previously excluded all profile-choice datasets. This folder is the proposed explicit exception for this synthetic dataset only; the existing `data/` directory remains ignored.
