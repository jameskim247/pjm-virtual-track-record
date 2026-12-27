# CurrentIQ · PJM Virtual Trading

PJM virtual bids and offers trade the difference between day-ahead and real-time prices at a location.

**Simulated results · January 1, 2023 – December 26, 2026 · 1,456 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

Recent results include estimates. [Dates and basis](methodology.md#recent-results)

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Balanced](data/strategies/balanced/daily.csv)** | $2.04M | 4.28 | 79.0% | -7.6% | -$112K | 44 / 48 |
| **[Long](data/strategies/long/daily.csv)** | $2.25M | 3.90 | 74.1% | -6.1% | -$149K | 39 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.05M | 2.80 | 46.4% | -13.2% | -$216K | 39 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

![Cumulative simulated trading P&L and drawdown for Balanced and Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 26 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,133,002 | $2,141,918 | $1,652,712 | $3,220,008 | $8,147,640 |
| Long | $1,082,422 | $2,088,648 | $1,559,665 | $4,244,157 | $8,974,892 |
| Short | $506,771 | $1,354,367 | $1,228,658 | $1,105,332 | $4,195,129 |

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
