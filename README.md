
# Credit Risk Portfolio Management & Stress Testing

## Project Overview

This project focuses on credit risk portfolio management and stress testing through the analysis of a simulated portfolio of 50,000 loans across 10 industry sectors.

It combines financial risk management concepts with data analytics to assess credit exposure, monitor portfolio risk, and evaluate the impact of adverse credit scenarios.

## Objectives

- Analyze credit risk exposure by industry sector and credit rating.
- Assess key credit risk indicators: PD, LGD, EAD, and Expected Loss.
- Perform data quality and consistency checks.
- Evaluate portfolio sensitivity through stress testing.
- Analyze Risk-Weighted Assets (RWA) under Basel III.
- Explore Expected Credit Loss (ECL) principles under IFRS 9.

## Dataset

The dataset contains 50,000 simulated loans across 10 industry sectors, including the following risk indicators:

| Indicator | Description |
|---|---|
| PD | Probability of Default |
| LGD | Loss Given Default |
| EAD | Exposure at Default |
| EL | Expected Loss |
| RWA | Risk-Weighted Assets |
| Credit Rating | Borrower creditworthiness |
| Default Status | Loan default indicator |

## Methodology

### 1. Data Understanding & Portfolio Analysis

- Exploratory data analysis and data quality assessment.
- Missing value, duplicate, and date consistency checks.
- Credit risk analysis by industry sector and credit rating.
- Validation of Expected Loss calculations:

  **EL = PD × LGD × EAD**

- Identification of inconsistencies in baseline stress testing figures.
- Recalculation of baseline Expected Loss using loan-level data.

![Credit Risk Exposure by Sector](images/exposure_by_sector.png)

### 2. Credit Risk Stress Testing

Simulation of an adverse credit scenario based on the following assumptions:

| Risk Parameter | Stress Assumption |
|---|---|
| Probability of Default | +50% |
| Loss Given Default | +10 percentage points |
| Exposure at Default | Unchanged |

The analysis measures the impact of credit deterioration on portfolio Expected Loss and identifies the sectors contributing most to the increase in risk.

![Baseline vs. Stressed Expected Loss](images/baseline_vs_stressed_el.png)

![Stress Loss Contribution by Sector](images/stress_loss_by_sector.png)

### 3. Basel III – Risk-Weighted Assets

- Analysis of portfolio Risk-Weighted Assets.
- Calculation of RWA density.
- Comparison of RWA density across credit ratings.
- Analysis of credit risk exposure in relation to regulatory capital requirements.

![RWA Density by Credit Rating](images/rwa_density_by_rating.png)

### 4. IFRS 9 – Expected Credit Loss

Illustrative loan-level simulation of credit risk deterioration:

- Stage 1: 12-month Expected Credit Loss.
- Stage 2: Lifetime Expected Credit Loss.
- Analysis of the impact of increasing credit risk on impairment estimates.

## Key Findings

| Key Indicator | Result |
|---|---:|
| Portfolio Size | 50,000 loans |
| Industry Sectors | 10 |
| Expected Loss Increase Under Stress | +78.6% |
| Portfolio RWA Density | 15.5% |

- Portfolio Expected Loss increased by 78.6% under the adverse credit scenario.
- The Financials sector contributed the most to the increase in Expected Loss.
- Data validation identified inconsistencies in the original baseline stress testing figures, highlighting the importance of reliable risk data and independent calculation checks.

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Exploratory Data Analysis
- Data Visualization

## Project Scope

This project uses a synthetic credit portfolio to explore credit risk management, stress testing, Basel III RWA analysis, and IFRS 9 ECL principles through illustrative simulations.
