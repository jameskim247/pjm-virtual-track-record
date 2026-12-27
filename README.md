# CurrentIQ · PJM Virtual Trading

PJM virtual bids and offers trade the difference between day-ahead and real-time prices at a location.

**Simulated results · January 1, 2023 – December 17, 2026 · 1,447 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Balanced](data/strategies/balanced/daily.csv)** | $2.06M | 4.31 | 79.8% | -7.6% | -$112K | 44 / 48 |
| **[Long](data/strategies/long/daily.csv)** | $2.27M | 3.94 | 75.0% | -6.1% | -$149K | 39 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.06M | 2.80 | 46.5% | -13.2% | -$216K | 39 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

![Cumulative simulated trading P&L and drawdown for Balanced and Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 17 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,133,002 | $2,141,918 | $1,652,712 | $3,246,311 | $8,173,943 |
| Long | $1,082,422 | $2,088,648 | $1,559,665 | $4,287,878 | $9,018,613 |
| Short | $506,771 | $1,354,367 | $1,228,658 | $1,095,776 | $4,185,573 |

Dollar results cover only the dates shown. Individual years are not annualized.

## Daily P&L correlation

| Strategy | Balanced | Long | Short |
| :--- | ---: | ---: | ---: |
| Balanced | — | +0.89 | +0.63 |
| Long | +0.89 | — | +0.46 |
| Short | +0.63 | +0.46 | — |

The alternatives share market exposure. Combining them would require a separate auction and funding analysis. Low average correlation can coexist with large losses on the same day.

## Hosting a strategy or portfolio

[Contact James Kim, PhD](mailto:info@currentiq.app) to evaluate a complete strategy or portfolio at your desk’s proposed size. A smaller pilot requires its own execution and funding review.

Historical simulations do not establish achievable fills or future returns. [CurrentIQ](https://currentiq.app/)

[Daily commitments](commitments.csv) link simulated results to decisions recorded before the bidding cutoff. [How to verify](data/README.md#decision-verification)
