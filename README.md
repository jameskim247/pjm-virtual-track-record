# CurrentIQ · PJM Virtual Trading

PJM virtual bids and offers trade the difference between day-ahead and real-time prices at a location.

**Simulated results · January 1, 2023 – December 27, 2026 · 1,457 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Balanced](data/strategies/balanced/daily.csv)** | $2.04M | 4.28 | 79.0% | -7.6% | -$112K | 44 / 48 |
| **[Long](data/strategies/long/daily.csv)** | $2.25M | 3.90 | 74.1% | -6.1% | -$149K | 39 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.05M | 2.80 | 46.3% | -13.2% | -$216K | 39 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

![Cumulative simulated trading P&L and drawdown for Balanced and Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 27 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,133,002 | $2,141,918 | $1,652,712 | $3,219,946 | $8,147,578 |
| Long | $1,082,422 | $2,088,648 | $1,559,665 | $4,244,113 | $8,974,848 |
| Short | $506,771 | $1,354,367 | $1,228,658 | $1,105,206 | $4,195,004 |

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

[Daily IDs](data/decisions.csv) · [How to verify a result](data/README.md#decision-verification)
