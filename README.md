# Logistics and Supply Chain Data Analysis

Independent academic project by Aisha Mohamed Hussein, exploring operational performance using Python and statistical methods.

## Project overview

The project presentation describes 32,065 hourly observations from a Southern California logistics network, covering January 2021–January 2024, with 26 features and four targets.

## Methodology

- Data cleaning and timestamp-based feature engineering
- Outlier detection and IQR-based winsorisation
- Exploratory data analysis and visualisation
- Multiple linear regression, one-way ANOVA and logistic regression
- Bayesian inference, proportion testing and an independent samples t-test

## Reported findings

| Research question | Reported finding |
|---|---|
| Delivery time deviation | Multiple regression was not statistically significant (p = 0.380). |
| Fuel consumption across risk categories | ANOVA was not significant (p = 0.742). |
| Order fulfilment | Logistic regression was not significant (p = 0.600). |
| Performance benchmark | The reported observed rate of 61.7% was below the project's 85% comparison benchmark. |
| Loading time | The one-tailed t-test was not significant (p = 0.939). |

The presentation uses both fulfilment and on-time delivery terminology for the benchmark analysis. The exact outcome definition and the benchmark's provenance should be verified before interpreting this as an operational KPI. Non-significant findings do not establish that effects are absent.

## Project materials

- [Original presentation](Logistics_Analysis_Presentation.pptx)

## Reproducibility

This repository is a project case study. The original Python notebook and dataset are currently unavailable, so the results above are reported from the presentation and have not been independently reproduced. The original code and dataset may be added later if recovered and permitted to share.
