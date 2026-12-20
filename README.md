# CurrentIQ | PJM Virtual Trading

Jan 1, 2023 to Dec 19, 2026 · 1,449 daily observations

Simulated P&L in USD. Includes estimates pending ISO updates. See daily records.

[Investor brief (PDF)](data/docs/currentiq-pjm-investor-brief.pdf) · [Investor overview](data/docs/pjm-investor-overview.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$5,898,718** | **4.069** | **-$188,528** | **-$47,687** |

![Cumulative P&L and drawdown](data/docs/assets/performance.svg)

## Annual results

| Year | P&L | Sharpe | Max drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|---:|
| 2023 | $629,144.19 | 2.203 | -$124,348 | -$37,426 | $1,276,057.18 | 51.81% |
| 2024 | $1,413,096.96 | 4.404 | -$93,100 | -$46,524 | $666,246.76 | 217.76% |
| 2025 | $996,504.83 | 3.613 | -$188,528 | -$47,687 | $1,354,551.23 | 76.89% |
| 2026 YTD | $2,859,972.40 | 5.685 | -$146,120 | -$45,191 | $1,463,141.09 | 201.48% |

Capital includes operating cash and a risk reserve. ROC includes 4% annual interest on available cash.

Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](data/core/daily.csv) · [Weekly](data/core/weekly.csv) · [Monthly](data/core/monthly.csv) · [Annual](data/core/summary.csv) · [Capital and ROC](data/core/capital.csv) · [Performance](data/core/performance.csv)
