# Crypto Quant Strategies

Two systematic cryptocurrency trading research projects developed for **Inter IIT Tech Meet 15.0 — Quant '26, Phase 1**.

This repository contains separate daily-bar strategies for BTC/USDT and ETH/USDT. Both use custom Python backtesting code rather than a third-party backtesting engine.

> **Research disclaimer:** These are historical backtests, not live or paper-trading track records. Reported performance is based on the supplied notebooks and reports. Results are sensitive to assumptions, execution modelling, data quality and parameter selection. Past performance does not imply future results.

## Projects

| Project | Approach | Key components |
|---|---|---|
| [BTC/USDT](btc/README.md) | Long/short, three-sleeve strategy | KNN-filtered Donchian long, bear-regime short, volatility-targeted fill |
| [ETH/USDT](eth/README.md) | Long-only, risk-managed momentum | Momentum breadth, robust range-based GARCH volatility, Expected Shortfall sizing, crash overlay |

## Repository layout

```text
Crypto-Quant-Strategies/
├── README.md
├── requirements.txt
├── .gitignore
├── AUDIT_NOTES.md
├── btc/
│   ├── README.md
│   ├── BTC_USDT.ipynb
│   ├── reports/
│   │   ├── BTC_README.pdf
│   │   └── BTC_REPORT.pdf
│   └── results/
│       ├── btc_performance_summary.csv
│       ├── btc_quarterly_performance.csv
│       └── btc_strategy_trades.csv
└── eth/
    ├── README.md
    ├── ETH_USDT.ipynb
    ├── figures/
    │   ├── 01_equity_curve.png
    │   └── 02_drawdown.png
    └── reports/
        ├── ETH_README.pdf
        └── ETH_REPORT.pdf
```

## Reported backtest snapshot

The following values are transcribed from the supplied strategy reports and notebook outputs. They have not been independently reproduced as part of preparing this repository.

| Metric | BTC/USDT | ETH/USDT |
|---|---:|---:|
| Backtest period | 2021–2025 | 2021–2025 |
| Starting capital | 100,000 USDT | 100,000 USDT |
| Reported total return | 413.96% | 448.86% |
| Reported CAGR | 39.53% | 40.60% |
| Sharpe ratio | 1.46 | 0.98 |
| Maximum drawdown | -17.78% | -37.59% |
| Buy-and-hold return | 164.85% | 307.68% |
| Modelled transaction cost | 0.15% | 0.15% |

**Important:** The BTC trade file contains 44 trade records, including one position still open at the end of the evaluation window. The report's “44 closed trades” label should be corrected; there are 43 closed trades and one open trade record. Its reported win rate includes all 44 records.

The ETH backtest currently records final equity before charging the final position's liquidation fee. Re-run the corrected notebook before treating the displayed ETH performance figures as final.

## Getting started

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open the relevant notebook in Jupyter, VS Code or Google Colab.
5. Run its cells from top to bottom.

The notebooks download historical Binance daily OHLCV data when the relevant local cache is absent. An internet connection is therefore required for a fresh run. See each project README for its data period, assumptions and execution details.

## Data and reproducibility

- Market data: Binance public historical market-data endpoints/archive.
- Bar frequency: daily OHLCV.
- Benchmark: buy-and-hold over the strategy evaluation window.
- Costs: 0.15% per transaction/fill as implemented in each notebook.
- Both strategies model execution timing and costs; neither models every real-world market impact, liquidity, funding or operational constraint.

For exact assumptions and strategy definitions, consult the individual project README and report PDFs.

## Limitations

- Historical performance is not evidence of future profitability.
- Parameters were selected or evaluated using the 2021–2025 period; this is not a clean untouched out-of-sample test.
- Daily-bar execution assumptions cannot fully reproduce intraday fills, spread, market impact, exchange outages or liquidity constraints.
- Crypto market structure, fees and funding conditions change over time.
- A robust evaluation should include a genuinely held-out period, walk-forward testing, parameter sensitivity, alternative cost assumptions and independent data checks.

## Project context

Developed as part of **Inter IIT Tech Meet 15.0 — Quant '26, Phase 1**.

The notebooks and reports are the primary technical artifacts. Please read the relevant report before interpreting the headline metrics.
