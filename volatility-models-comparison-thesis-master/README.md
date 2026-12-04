# FTSE 100 Volatility Forecasting – Model Comparison

## Overview

This project compares different statistical models and model combinations for forecasting the volatility of the FTSE 100 index.

The study evaluates **250 models**, including Naive, ARMA, GARCH, and HAR models, along with different forecasting combinations.

The main objective is to identify how accurately these models forecast market volatility and whether combining multiple models improves prediction performance.

**Research:** Master's Thesis in Finance – University of Minho  
**Grade:** 20/20

## Key Findings

- Compared **74 individual forecasting models** using out-of-sample performance.
- Tested an additional **176 model combinations**.
- GARCH and HAR models generally performed similarly in volatility forecasting.
- Combining forecasts slightly improved average performance and reduced prediction variability.
- Complex weighting methods such as Lasso, Ridge, and Elastic Net did not consistently improve results.
- Most well-performing models showed similar accuracy, highlighting the importance of evaluating models based on their practical financial applications.

## Technologies Used

- **R** – Statistical analysis and model development
- **ARMA, GARCH, HAR** – Volatility forecasting models
- **Lasso, Ridge, Elastic Net** – Regularized regression
- **Time Series Analysis** – Financial data modeling and forecasting

## Project Structure

```text
├── data/
│   └── ftse100/
│       ├── clean_data/
│       ├── measures/
│       └── raw_data/
│
├── R_exec/
│   └── ftse100/
│       ├── 0_clean_raw_data.R
│       ├── 1_create_volatility_measures.R
│       ├── 2_run_individual_models.R
│       └── 3_run_model_combinations.R
│
├── R_notebooks/
│   ├── empirical_analysis/
│   ├── methodology/
│   └── html_output/
│
├── R_scripts/
│   ├── 0_har_model.R
│   ├── 2_arma_models.R
│   ├── 2_garch_models.R
│   ├── 2_har_models.R
│   ├── 2_naive_models.R
│   ├── 3_averaging_comb.R
│   ├── 3_regularization_comb.R
│   └── 4_mcs_test.R
│
└── requirements.R
```

## How to Run

1. Install **R 3.6.3** or a compatible version.
2. Install the required packages from `requirements.R`.
3. Run the scripts inside `R_exec/ftse100/` in numerical order.
4. Keep the repository root as your working directory.
5. Run the notebooks inside `R_notebooks/` to explore the analysis, graphs, and results.

## Dataset

The project uses FTSE 100 historical market data from 2000–2010.

Data sources include:
- OlsenData – FTSE 100 intraday prices.
- Oxford-Man Institute – Realized volatility data.
- Thomson Reuters Datastream – FTSE 100 prices and volatility index.
- UK Bank Holidays and British Summer Time records.

**Note:** The original dataset is proprietary and is not included in this repository. Public data sources and their required formats are documented in the project.

## Research & Reference

This project is based on my Master's thesis:


[Additional Research Information](http://repositorium.sdum.uminho.pt/handle/1822/69725)
