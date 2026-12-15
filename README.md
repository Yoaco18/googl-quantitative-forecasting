# GOOGL Quantitative Price Forecasting & Stochastic Crash Simulation (2016-2026)

Quantitative finance and time-series modeling project analyzing Alphabet Inc. (`GOOGL`) across 2,512 trading days (December 2016 to December 2026). The pipeline combines leakage-free supervised machine learning with exponential time-decay sample weighting for 5-day horizon forecasting and a Merton Jump-Diffusion Monte Carlo simulation calibrated to historical tail-risk events for 1-year scenario projection, ending with a 2-page interactive Power BI report.

## Key Quantitative Findings

- Non-Stationarity and Fat-Tail Risk: Augmented Dickey-Fuller (ADF) tests confirmed non-stationarity in raw closing prices ($p = 0.8966$) versus strict stationarity in daily log-returns ($p < 0.0001$). Across the 10-year period, `GOOGL` recorded a maximum drawdown of -44.32%, 61 single-day drops exceeding 4%, and a return kurtosis of 7.95 (compared to 3.0 for a Gaussian distribution), justifying jump-diffusion modeling over standard Brownian motion.
- Short-Term Backtesting (5-Day Horizon, 492 Out-of-Sample Days): Using a chronological 80/20 split and exponential sample weighting (half-life of 630 trading days), Ridge Regression achieved an MAE of $10.08 and MAPE of 3.75% (RMSE: $13.82), while Gradient Boosting achieved an MAE of $10.12 (MAPE: 3.75%, RMSE: $13.79). Consistent with weak-form market efficiency during high-volatility regimes, neither technical model outperformed the Naive Baseline (MAE: $9.82, MAPE: 3.65%).
- 1-Year Stochastic Simulation (1,000 Jump-Diffusion Paths): Starting from $266.59 USD, the 252-day Poisson jump-diffusion model projects a base case median (P50) of $317.68 USD (+19.2%), an optimistic scenario (P90) of $472.12 USD (+77.1%), and a bear/crash scenario (P10) of $209.58 USD (-21.4%), with a 1-year 95% Value at Risk (VaR) of -$85.01 per share and a 29.5% probability of negative annual return.

## Repository Structure

```text
GOOGL_Quantitative_Forecasting/
├── assets/
│   ├── 01_eda_drawdowns_distribution.png   # 10Y price, drawdowns, and fat-tails KDE
│   ├── 02_ml_backtest_and_montecarlo.png   # 5D ML backtest and 1Y jump-diffusion cone
│   ├── 03_dashboard_page1.png              # Power BI Page 1: Backtesting and risk profile
│   └── 04_dashboard_page2.png              # Power BI Page 2: 1-year Monte Carlo simulation
├── dashboard/
│   └── googl_quantitative_dashboard.pbix   # Interactive 2-page Power BI report
├── data/
│   ├── raw/
│   │   └── googl_10y_raw.csv               # Raw OHLCV dataset (2016-2026)
│   └── processed/
│       ├── googl_historical_technicals.csv # Technical indicators and drawdown series
│       ├── googl_backtesting_5d.csv        # Out-of-sample 5-day ML predictions and errors
│       └── googl_montecarlo_1y.csv         # 252-day percentile cones and crash paths
├── notebooks/
│   └── 01_googl_forecasting_and_montecarlo.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Methodology and Visual Results

### 1. Exploratory Financial Analysis and Tail-Risk Diagnosis
Engineered stationary daily log-returns $r_t = \ln(P_t / P_{t-1})$ and peak-to-trough drawdown series across a decade of market cycles, capturing the 2020 market shock, the 2022 bear market, and 2026 volatility.

![EDA Drawdowns and Distribution](assets/01_eda_drawdowns_distribution.png)

### 2. Dual Modeling Framework: Short-Term ML and Long-Term Jump-Diffusion
- Leakage-Free Feature Engineering: Built 11 strictly lagged technical predictors (`Return_Lag_1` through `Return_Lag_10`, `Dist_SMA10`, `Dist_SMA50`, `Volatility_20d`, `Intraday_Range`, `Volume_Change_5d`, and `RSI_14`), scaled exclusively on the training set.
- Merton Jump-Diffusion Simulation: Combined recency-weighted drift and volatility with a Poisson jump process calibrated to historical sharp drops ($r_t < -3.5\%$) to simulate sudden market crashes across 252 trading days.

![ML Backtest and Monte Carlo](assets/02_ml_backtest_and_montecarlo.png)

### 3. Executive Power BI Dashboard
- Page 1 (Short-Term ML Backtesting and Risk Profile): Tracks current price ($266.59), 10-year max drawdown (-44.32%), Ridge MAE ($10.08), MAPE (3.75%), and out-of-sample forecast curves.
- Page 2 (1-Year Stochastic Simulation): Displays P10/P50/P90 price cones, 95% Value at Risk (-$85.01), and individual simulated crash trajectories.

![Power BI Page 1](assets/03_dashboard_page1.png)
![Power BI Page 2](assets/04_dashboard_page2.png)

## Tech Stack

- Python: `yfinance`, `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`
- Business Intelligence: Power BI Desktop (DAX measures, time-series modeling, custom currency and percentage formatting)