# Cannabis Legalization and Canadian Labour Productivity (Python)

*Causal evaluation of Canada's 2018 recreational cannabis legalization using the synthetic control method.* Group project for ECON 526 at UBC, co-authored with Roa'a Hamed.

> This folder is a shortened version of the project. The full notebook, including covariate selection and additional robustness checks, is in the full repository: https://github.com/khushishah-18/ECON-526---Roa-a-Khushi

**Writing sample:** the final submitted paper is included in this folder: [ECON 526 - SCM Cannabis.pdf](ECON%20526%20-%20SCM%20Cannabis.pdf).

## Research question

Did the legalization of recreational cannabis in Canada in 2018 causally affect labour productivity?

## Data

- Labour productivity (GDP per hour worked, USD) and country-level covariates for 37 countries, annual, 1997 to 2023 (`scm_dataset.csv`)
- Treated unit: Canada. Pre-treatment period 1997 to 2018, post-treatment period 2019 to 2023.
- Donor pool: the 35 other countries in the dataset, after excluding the Netherlands (decriminalization). The code's exclusion list also names the United States (state-level legalization during the pre-treatment period), although it is not in the dataset.

## Method

- **Synthetic control** with donor weights constrained to be non-negative and sum to one (simplex), matching on productivity, investment and industry, using the `scpi_pkg` package. Variables are standardized before estimation.
- **Treatment effect** is the gap between Canada's actual productivity and its synthetic control.
- **Placebo (permutation) inference:** the same procedure is applied to each donor country as if it had been treated, then compared with Canada's gap using post/pre prediction error ratios and placebo-based p-values.

## Results

Canada's gap relative to its synthetic control (USD per hour worked) was small and mixed in sign across the post-treatment years: -0.31 (2019), +2.66 (2020), +0.42 (2021), +0.60 (2022) and -0.43 (2023). None of these is unusual relative to the placebo distribution (one-sided placebo p-values between 0.44 and 0.78), so the analysis does not provide evidence of an effect on aggregate productivity. The post-treatment period is short, which limits what the method can detect.

![Gap in labour productivity between Canada and its synthetic control, 1997 to 2023](figures/canada_gap.png)

**Difference from the paper:** in the submitted paper and full notebook, the placebo tests match donor countries on productivity only. This version matches them on the same three predictors as Canada and counts Canada in the p-value. The p-values therefore differ from the paper's, but the conclusion is the same.

## Files

| File | Description |
|---|---|
| `SCM - Cannabis (sample).ipynb` | Shortened notebook: data preparation, synthetic control estimation, treatment effects, and placebo inference |
| `scm_dataset.csv` | Dataset used in the analysis |
| `ECON 526 - SCM Cannabis.pdf` | Final submitted paper |

## Running the notebook

Install the packages: `pip install pandas numpy matplotlib scikit-learn plotly scpi_pkg`. Open the notebook from this folder so that it can find `scm_dataset.csv`.
