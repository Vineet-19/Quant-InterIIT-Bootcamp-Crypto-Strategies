# BTC/USDT — Regime-Aware Three-Sleeve Strategy

**Inter IIT Tech Meet 15.0 | Quant '26 — Phase 1**

A daily-bar systematic strategy combining a KNN-filtered Donchian long sleeve, a bear-regime short sleeve and a volatility-targeted fill sleeve. The backtest engine is implemented with NumPy and pandas; scikit-learn is used for the KNN model.

## Strategy design

### 1. Long sleeve — KNN-filtered Donchian breakout

- Candidate entry: close breaks above the previous 10-day Donchian high and is above the 150-day moving average.
- KNN entry filter: a distance-weighted KNeighborsRegressor estimates the five-day forward return using seven features.
- The model uses only historical breakout samples whose forward labels are already known at the decision time.
- Entry requires a predicted five-day return of at least 1.5%.
- Long exposure is 1.2x; exits use the three-day Donchian low / trend filter and the configured ATR trail.

### 2. Short sleeve — bear-regime breakdown

- Shorts are gated by slow-bear or fast-crash regime conditions.
- Entry requires a 10-day-low breakdown while below the short-term moving average.
- Position size is volatility-targeted and capped.
- ATR trailing stops and regime exits control risk.

### 3. Fill sleeve — volatility-targeted exposure

- Uses otherwise idle capital when the long and short sleeves are flat and the bear-regime filter is inactive.
- Exposure is volatility-targeted and scaled down.
- A rebalance band limits turnover.

## Backtest setup

- Asset: BTC/USDT.
- Frequency: daily.
- Data window: 2021-01-01 to 2025-12-31.
- Evaluation begins after a 30-bar warm-up.
- Initial capital: 100,000 USDT.
- Modelled transaction cost: 0.15% per transaction.
- Annualisation: 365 days.
- The three sleeve return streams are added together; the notebook includes a decomposition consistency assertion.

## Reported results

| Metric | Strategy | Buy & hold |
|---|---:|---:|
| Total return | 413.96% | 164.85% |
| CAGR | 39.53% | 21.92% |
| Sharpe (rf = 0) | 1.46 | 0.63 |
| Maximum drawdown | -17.78% | -76.63% |
| Longest drawdown | 243 days | 846 days |
| Average gross exposure | 37.4% | 100% |

These are the values reported by the supplied notebook and report. They are historical backtest results, not live performance.

### Trade-count clarification

The supplied trade CSV contains 44 records: 43 closed trades and one position marked `still_open=True` at the end of the sample. The report currently labels the total as 44 closed trades, and its 52.27% win rate includes the open record. Treat trade-level statistics as provisional until recalculated on closed trades only.

## Run

Open `BTC_USDT.ipynb` and execute the cells from top to bottom. The notebook downloads daily BTCUSDT candles from Binance's public historical archive.

Dependencies are listed in the repository-level `requirements.txt`.

## Files

- `BTC_USDT.ipynb` — strategy logic, custom backtest, metrics and robustness analysis.
- `reports/BTC_REPORT.pdf` — detailed strategy report.
- `reports/BTC_README.pdf` — original project README.
- `results/` — supplied summary, quarterly performance and trade-level CSV outputs.

## Limitations

The results are in-sample for the 2021–2025 period; parameter selection and evaluation use the same historical window. Daily close-based modelling does not fully represent intraday execution, market impact, funding variability or all financing costs. The reported base case sets funding/financing costs to zero. Validate on unseen data and recalculate the open-trade statistics before relying on the headline results.
