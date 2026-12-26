# CurrentIQ · PJM Virtual Trading

PJM virtual bids and offers trade the difference between day-ahead and real-time prices at a location.

**Simulated results · January 1, 2023 – November 30, 2026 · 1,430 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Balanced](data/strategies/balanced/daily.csv)** | $2.08M | 4.33 | 80.4% | -7.6% | -$112K | 43 / 47 |
| **[Long](data/strategies/long/daily.csv)** | $2.28M | 3.94 | 75.2% | -6.1% | -$149K | 38 / 47 |
| [Short](data/strategies/short/daily.csv) | $1.05M | 2.76 | 46.1% | -13.2% | -$216K | 38 / 47 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows lead the full-period ranking.

![Cumulative simulated trading P&L and drawdown for Balanced and Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Nov 30 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,133,002 | $2,141,918 | $1,652,712 | $3,208,333 | $8,135,965 |
| Long | $1,082,422 | $2,088,648 | $1,559,665 | $4,206,520 | $8,937,255 |
| Short | $506,771 | $1,354,367 | $1,228,658 | $1,010,968 | $4,100,766 |

Dollar results cover only the dates shown. Individual years are not annualized. Actual nodal depth, bid awards and uplift can differ from the modeled amounts.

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
