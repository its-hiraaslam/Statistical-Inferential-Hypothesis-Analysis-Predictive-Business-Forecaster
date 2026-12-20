<p align="center"><img src="assets/banner.svg" alt="Statistical Inferential Hypothesis Analysis & Predictive Business Forecaster" width="100%"></p>

## The Project in 3 Steps

<p align="center"><img src="assets/pillars.svg" alt="Business problem, analytical approach, key results" width="100%"></p>

## Data Visualizations & Model Outputs

### Statistical test results

<p align="center"><img src="assets/test_results.svg" alt="ANOVA, Chi-Square and T-Test results" width="100%"></p>

<p align="center"><img src="assets/pvalues_and_means.svg" alt="p-values and average revenue per order" width="100%"></p>

### Revenue forecast

<p align="center"><img src="assets/forecast_chart.svg" alt="6-month revenue forecast with 95% confidence interval" width="100%"></p>

<p align="center"><img src="assets/forecast_by_month.svg" alt="Forecast by month with 95% confidence interval" width="100%"></p>

| Month | Forecast | Lower 95% | Upper 95% |
|-------|----------|-----------|-----------|
| Sep 2035 | $27,922.04 | $15,973.66 | $39,870.42 |
| Oct 2035 | $26,371.87 | $13,427.58 | $39,316.16 |
| Nov 2035 | $27,956.30 | $14,394.28 | $41,518.31 |
| Dec 2035 | $28,238.42 | $14,129.03 | $42,347.80 |
| Jan 2036 | $29,203.28 | $14,565.84 | $43,840.71 |
| Feb 2036 | $27,830.82 | $12,684.54 | $42,977.09 |

**Model accuracy (last 6 months held out):** RMSE **$5,398.51** · MAE **$4,273.14**

## Workflow & Analytics Pipeline

<p align="center"><img src="assets/analysis_workflow.svg" alt="Hypothesis and analysis workflow" width="100%"></p>

<p align="center"><img src="assets/analytics_pipeline.svg" alt="5-stage analytics pipeline" width="100%"></p>

## Recommendations for Stakeholders

- **Regions:** keep inventory and marketing budgets balanced; no region significantly under- or over-performs.
- **Payments:** keep all payment options available for all categories; category and payment method are independent.
- **Discounts:** discounted orders averaged $181.80 less ($1,019.48 vs $1,201.28) but not significantly (p = 0.1296). Next step: run a properly designed A/B test before changing discount strategy.
- **Planning:** expect about $26.4K–$29.2K per month for Sep 2035 – Feb 2036, with a wide 95% range ($12.7K–$43.8K).

## About the Data & Limitations

- Dataset: `ecommerce_sales_analytics_5000.csv`, 5,000 orders, 12 columns, no missing values. Order dates run up to 2035-09-09 and are used exactly as they appear in the data.
- **Synthetic dataset:** order dates are simulated (up to 2035-09-09), so the forecast months (Sep 2035 - Feb 2036) are simulated future periods.
- The last month (Sep 2035) is incomplete, so it is excluded from model training.
- SARIMA orders are fixed (1,1,1)(1,1,1,12) and were not tuned; test assumption checks (normality, equal variances) are not part of the notebook, and the t-test uses the Welch version.
- RMSE ($5,398.51) is about 20% of the monthly forecast and the 95% interval is wide ($12.7K-$43.8K), so treat the forecast as a rough planning range, not a precise prediction.

## Run It Yourself

```bash
git clone https://github.com/its-hiraaslam/Statistical-Inferential-Hypothesis-Analysis-Predictive-Business-Forecaster.git
cd Statistical-Inferential-Hypothesis-Analysis-Predictive-Business-Forecaster
pip install -r requirements.txt
jupyter notebook sales_forecasting_analysis.ipynb
```

Place `ecommerce_sales_analytics_5000.csv` in the same folder as the notebook, then use *Kernel → Restart & Run All*. On Windows use `py -m pip ...`; on Linux/macOS `python3 -m pip ...`.

```text
Statistical-Inferential-Hypothesis-Analysis-Predictive-Business-Forecaster/
├── README.md
├── requirements.txt
├── sales_forecasting_analysis.ipynb     # all code, outputs and findings
└── assets/                              # README graphics and the forecast chart
```

---

**Author:** Hira Aslam · [github.com/its-hiraaslam](https://github.com/its-hiraaslam)
