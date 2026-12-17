# CurrentIQ | PJM Virtual Trading

Jan 1, 2023 to Dec 15, 2026 · 1,445 daily observations  
Simulated net P&L in USD includes provisional estimates.

**Provisional net P&L within 2026-12-11 through 2026-12-15.** Pending charges use prior published rates. The latest reserve date used for these estimates is 2026-12-10. Dates before December 15, 2026 are retrospective simulations. Subsequent dates are paper results. Estimates affect totals, Sharpe and drawdowns.

In the CSV files, `provisional` flags estimates and `partial_provisional` also flags missing days. Reported day counts include estimates.

[Investor brief (PDF)](data/docs/currentiq-pjm-investor-brief.pdf) · [Investor overview](data/docs/pjm-investor-overview.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$5,588,484** | **3.862** | **-$201,759** | **-$47,884** |

![Cumulative P&L and drawdown](data/docs/assets/performance.svg)

## Annual results

| Year | P&L | Maximum drawdown | Worst day |
|---|---:|---:|---:|
| 2023 | $570,718 | -$149,567 | -$37,625 |
| 2024 | $1,336,625 | -$96,344 | -$46,694 |
| 2025 | $926,563 | -$201,759 | -$47,884 |
| 2026 | $2,754,577 | -$149,644 | -$45,389 |

## Coverage

Blank amounts are pending and excluded from totals. A zero is a reported result. Each period shows reported days and calendar days within the dates shown. Partial periods include only reported days.

## Risk

Market prices, liquidity and execution costs can change results. Losses can exceed the drawdown shown.

Dec 11 to Dec 15, 2026 includes provisional net estimates. Verified charges will replace estimates. Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](data/core/daily.csv) · [Weekly](data/core/weekly.csv) · [Monthly](data/core/monthly.csv) · [Annual](data/core/summary.csv)
