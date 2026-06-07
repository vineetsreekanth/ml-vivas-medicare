# Vivas Medicare — Sales Intelligence & Forecasting
### A Data-Driven Study of a Community Pharmacy, Mysore

## Overview

This project analyses 3 years of operational data from a retail pharmacy in Mysore, Karnataka, operating in association with two consulting physicians. It combines exploratory data analysis across multiple dimensions with a machine learning model to predict daily pharmacy sales based on patient footfall, doctor availability, and day-of-week patterns.

## Objectives

1. **Trend Analysis** — Understand revenue growth over 3 years, identify seasonal patterns, and quantify each doctor's contribution to pharmacy revenue
2. **Predictive Modelling** — Build and evaluate regression models to forecast daily sales using patient footfall and temporal features

## Dataset

Proprietary operational data collected from a live pharmacy. Not a public dataset.

| Sheet | Description | Period |
|-------|-------------|--------|
| 9 Month Sales | Daily sales + patient counts | Apr–Dec 2025 |
| Doctor Wise Contribution | Monthly revenue by doctor | 2024–2025 |
| Patient Count over FY | Monthly patient count by financial year | FY 23-24 to FY 25-26 |
| Sales and Avg over Years | Monthly total and average sales | 2024–2026 |

- **275 daily records** with NCR patient count, PNB patient count, and total sales
- Data pre-cleaned in Excel; further restructured in Python

## Key Findings

| # | Finding |
|---|---------|
| 1 | Pharmacy grew **18.2% YoY** from 2024 to 2025 — consistently across all 12 months |
| 2 | NCR patients show **0.75 correlation** with daily sales — the strongest predictor |
| 3 | NCR generates **3x higher revenue per patient** (₹589 vs ₹186) despite fewer daily visits |
| 4 | **Sundays generate ~40% less revenue** — a reliable and predictable weekly pattern |
| 5 | Linear Regression (R²=0.651) outperforms more complex models — relationship is fundamentally linear |
| 6 | NCR patient count alone drives **~67% of the model's predictive power** |

## Project Structure
## Methodology

### EDA (4 dimensions)
- **Daily Sales Analysis** — distributions, trends, day-of-week patterns
- **Monthly Sales Analysis** — year-on-year comparison (2024 vs 2025)
- **Doctor-wise Contribution** — NCR vs PNB revenue breakdown
- **Patient Count Trends** — footfall growth across 3 financial years

### Feature Engineering
| Feature | Type | Rationale |
|---------|------|-----------|
| NCR Patients | Numeric | Strongest correlation with sales (0.75) |
| PNB Patients | Numeric | Moderate correlation with sales (0.52) |
| DayOfWeek | Numeric (0–6) | Sundays show ~40% lower sales |

### Model Training
- **Temporal split**: Apr–Oct 2025 for training (214 days), Nov–Dec 2025 for testing (61 days)
- Three models compared: Linear Regression, Decision Tree, Random Forest
- 5-Fold Cross Validation applied to verify stability

### Results

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| **Linear Regression** | ₹2,761 | ₹3,507 | **0.651** ✅ |
| Random Forest | ₹2,845 | ₹3,658 | 0.620 |
| Decision Tree | ₹3,229 | ₹4,296 | 0.476 |

**5-Fold CV — Linear Regression: Mean R²=0.652, Std=0.084** (most stable across all folds)

## Tech Stack

- **Python** — pandas, numpy, matplotlib, seaborn, scikit-learn
- **Jupyter Notebook**
- **Excel** — initial data cleaning

## Business Recommendations

- Prioritise **NCR doctor availability** — his absence has the highest revenue impact
- Sunday staffing can be leaner given predictably lower sales
- Monitor NCR patient trends as an early indicator of monthly revenue performance