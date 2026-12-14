# ETH/USDT — Volatility-Targeted Momentum-Breadth Strategy

**Inter IIT Tech Meet 15.0 | Quant '26 — Phase 1**

A long-only daily strategy that combines multi-horizon momentum breadth with forecast-volatility sizing, an Expected Shortfall risk cap and a crash-response overlay. The backtesting engine is implemented in Python rather than using a third-party backtesting framework.

## Strategy design

### 1. Momentum breadth

Four lookback horizons (14, 30, 60 and 120 days) vote on trend direction. The number of positive horizons determines a position tier, from cash to full risk-sized exposure. Two-day confirmation and stepwise tier changes reduce reactions to one-day noise.

### 2. Volatility forecast

The notebook implements a robust range-based GARCH-style volatility model (BMpc-RGARCH) using Parkinson range variance. Parameters are refitted on a rolling historical window. The forecast is used to scale position size.

### 3. Tail-risk sizing

A rolling empirical Expected Shortfall estimate is calculated from standardised returns. Position size is capped by both the volatility target and the tail-risk budget, with no intended leverage.

### 4. Crash overlay

A sufficiently negative standardised daily return halves the target exposure for the configured five-day period.

## Backtest setup

- Asset: ETH/USDT.
- Frequency: daily.
- Warm-up data begins: 2020-01-01.
- Evaluation period: 2021-01-01 to 2025-12-31.
- Initial capital: 100,000 USDT.
- Modelled transaction cost: 0.15% per buy/sell fill.
- Signal timing: decision at the daily close; execution at the following day's open.
- Maximum target position: 100% (no intended leverage).

## Reported results — provisional pending accounting correction

| Metric | Strategy | Buy & hold |
|---|---:|---:|
| Total return | 448.86% | 307.68% |
| CAGR | 40.60% | — |
| Sharpe | 0.98 | — |
| Maximum drawdown | -37.59% | -79.30% |
| Closed trades | 29 | — |
| Win rate | 31.03% | — |
| Quarters beating buy & hold | 7 of 20 | — |

These figures are transcribed from the supplied report and executed notebook output. **They should be treated as provisional:** the current backtest stores final equity before charging the final position's liquidation fee. Correct the terminal accounting and rerun the notebook before presenting these values as final results.

## Run

Open `ETH_USDT.ipynb` in Jupyter, VS Code or Google Colab and execute all cells from top to bottom. If the cached daily data is absent, the notebook downloads ETHUSDT data from Binance. A fresh run requires internet access.

The notebook writes its generated files to `results/`, including trade history, equity curve, quarterly benchmark comparison, metrics and figures.

## Files

- `ETH_USDT.ipynb` — data pipeline, volatility model, risk sizing, signal logic, backtest, metrics and plots.
- `reports/ETH_REPORT.pdf` — detailed strategy report.
- `reports/ETH_README.pdf` — original project README.
- `figures/` — supplied equity-curve and drawdown charts.

## Limitations

The report explicitly notes that parameters were set using the 2021–2025 period. The period is therefore not a clean untouched out-of-sample validation. Daily OHLCV execution assumptions cannot fully capture intraday market impact, liquidity, funding or exchange conditions. Further held-out testing and parameter-sensitivity analysis are needed.
