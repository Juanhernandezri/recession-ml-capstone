# Can Machine Learning See the Next Recession Coming?

**An early-warning signal for US recessions and its economic value**

Juan Hernández Rivadeneira · AI for Finance · MiF AG-2 · Capstone project (Type A, free application)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/[your-username]/recession-ml-capstone/blob/main/recession_forecasting.ipynb)

---

## What this project does

Each month, the notebook estimates the probability that the US economy will be in an NBER recession at some point in the next 12 months. Six models are compared:

1. a probit on the yield-curve term spread (the New York Fed benchmark, Estrella and Mishkin, 1998);
2. a logit with all features;
3. an elastic-net logit;
4. a random forest;
5. XGBoost, the main model, declared before any out-of-sample results were seen;
6. a small neural network.

The product is an **early-warning system**, not an automated fund. To measure what the warning is worth in money, the probabilities of the probit benchmark and of XGBoost are fed into the same simple equity / T-bill switch rule and evaluated with financial metrics (Sharpe ratio, maximum drawdown, Calmar ratio, turnover, transaction costs) against buy-and-hold and a 60/40 portfolio.

All forecasts are **strictly out-of-sample and real-time consistent**:

- **Expanding window:** the models are re-estimated every January from 1985 to 2026, using only data available at that date.
- **Publication lags:** macroeconomic releases are lagged by one month.
- **Delayed recession dates:** NBER recession dates are treated as known only 12 months later, because the NBER announces turning points with a delay.
- **Hyperparameter tuning:** grids are chosen by purged time-series validation inside each training window.
- **Interpretability and calibration:** SHAP values explain every XGBoost forecast, and a calibration plot checks whether the probabilities can be taken at face value.

## Key results (out-of-sample, 1985–2026)

| | Yield-curve probit | XGBoost |
|---|---|---|
| AUC, all months | 0.68 | 0.85 |
| AUC, early-warning months only | 0.88 | 0.82 |
| Signal-driven switch: Sharpe ratio (buy & hold 0.59) | 0.58 | 0.58 |
| Signal-driven switch: max drawdown (buy & hold −50.3%) | −50.3% | −29.9% |
| Return during the 2008–09 recession (buy & hold −28.4%) | −28.4% | +9.9% |

See the manuscript for the full discussion.

## How to run

**Google Colab (recommended):** click the badge above, then *Runtime → Restart session and run all*. A full run takes about 10–15 minutes on a standard CPU.

**Locally:**

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute recession_forecasting.ipynb
```

## Data

The notebook downloads everything itself; no API key or account is needed.

- **FRED** (Federal Reserve Bank of St. Louis): `USREC`, `GS10`, `TB3MS`, `BAA`, `AAA`, `FEDFUNDS`, `UNRATE`, `PAYEMS`, `INDPRO`, `HOUST`, from `https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES>`.
- **Kenneth French data library**: Fama/French research factors, monthly and daily (market return and one-month T-bill), from `https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html`.

The data cut-off used in the manuscript is frozen in the settings cell (`MACRO_END = "2026-11"`, `MARKET_END = "2026-09"`). This means re-running the notebook later reproduces the reported numbers. Set both to `None` to update with the latest data.

A snapshot of the exact data used is also saved in `data/`.

## Repository structure

```
recession_forecasting.ipynb   # the full, documented pipeline (data → models → backtest → robustness → figures)
requirements.txt              # Python dependencies
tables/                       # every table of the manuscript, as CSV (written by the notebook)
figures/                      # every figure of the manuscript, as PNG (written by the notebook)
data/                         # snapshot of the downloaded data (written by the notebook)
```

| Manuscript | Notebook output |
|---|---|
| Table 2 | `tables/table2_forecast_accuracy.csv` and `tables/robust_early_warning.csv` |
| Table 3 | `tables/table3_strategy_performance.csv` |
| Table 4 | `tables/table4_crisis_episodes.csv` |
| Table 5, Annex B | `tables/robust_*.csv` |
| Figures 1–4, A1, A2 | `figures/fig1_*.png` to `figures/fig6_*.png` |
| Calibration (Figure A2) | `tables/calibration.csv` |

## Use of generative AI

Claude (Anthropic) was used as an assistant to help write and debug the code and to draft the manuscript. All results are produced by this notebook from the original data sources.
