<p align="center">
  <strong>STAT 507 · Autumn 2026</strong><br>
  Yizhou Li · Isaac Muhlestein · Joe Miller<br>
  November 18, 2026
</p>

## Project Overview

This project analyzes the RAND Health Insurance Experiment dataset (randhealth) to investigate medical utilization and its relationship with coinsurance and other individual characteristics.


## Data

The project uses the randhealth dataset from the R package camerondata.

- Dataset: randhealth

- Outcome of interest: mdvis (number of medical visits)

- Treatment variable: coins (coinsurance level)

- Individual identifier: zper

- Time variable: year


## Requirements

The following R packages are required to run the project:

- `tidyverse`
- `ggplot2`
- `performance`
- `patchwork`
- `emmeans`
- `ggeffects`
- `camerondata`
- `haven`
- `cobalt`
- `xtable`
