# 30100_immigration
# ML Project: Predicting Economic Mobility Outcomes for Black Men (Tract-level)

## Overview
This project uses tract-level data to predict an economic mobility outcome for Black males from low-income families. We build and compare a linear model and a tree-based model, interpret model behavior, and analyze where models fail to improve our understanding of the research question.

**Research question:** Which tract-level factors (family background, mobility/stability, neighborhood context) are most predictive of `kfr_black_male_p25`?

---

## Data
### Sources: https://www.census.gov/programs-surveys/ces/data/public-use-data/opportunity-atlas-data-tables.html
- `tract_outcomes_early.csv` (outcomes / subgroup mobility measures)
- `tract_covariates.csv` (tract-level contextual covariates)
