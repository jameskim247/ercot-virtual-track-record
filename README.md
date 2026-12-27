# CurrentIQ · ERCOT Virtual Trading

These strategies buy and sell day-ahead energy at Texas hubs and other settlement points for real-time settlement.

**Simulated results · January 1, 2023 – December 25, 2026 · 1,455 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Balanced](data/strategies/balanced/daily.csv)** | $1.02M | 3.94 | 52.7% | -8.2% | -$126K | 41 / 48 |
| **[Balanced + Long](data/portfolios/balanced-long/daily.csv)** | $1.48M | 4.12 | 45.3% | -7.8% | -$155K | 44 / 48 |
| [Long + Short](data/portfolios/long-short/daily.csv) | $1.58M | 4.14 | 47.8% | -9.7% | -$185K | 42 / 48 |
| [Long](data/strategies/long/daily.csv) | $605K | 3.33 | 50.4% | -8.3% | -$52K | 40 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.08M | 3.35 | 43.9% | -9.9% | -$156K | 42 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

**Included in the record** · December 1–25 · Balanced -$50,762.

![Cumulative simulated trading P&L and drawdown for Balanced and Balanced + Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 25 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,199,066 | $984,338 | $1,192,596 | $699,308 | $4,075,309 |
| Balanced + Long | $1,574,788 | $1,813,713 | $1,514,889 | $1,013,821 | $5,917,212 |
| Long + Short | $1,675,147 | $1,997,720 | $1,540,210 | $1,072,616 | $6,285,693 |
| Long | $530,045 | $1,030,979 | $460,108 | $389,322 | $2,410,454 |
| Short | $1,256,693 | $1,114,315 | $1,185,838 | $732,194 | $4,289,040 |

Dollar results cover only the dates shown. Individual years are not annualized. Impact is estimated from October 2026 for portfolios and from October 26 for individual strategies. Actual seller charges may vary. From December 19, the Long sizing calculation uses recovered credit inputs. Replaying the two preceding dates with those inputs changed some quantities. Prior results are preserved.

## Daily P&L correlation

| Strategy | Balanced | Long | Short |
| :--- | ---: | ---: | ---: |
| Balanced | — | +0.32 | +0.57 |
| Long | +0.32 | — | +0.08 |
| Short | +0.57 | +0.08 | — |

The portfolios model all component orders in the same auction. They are alternatives to the individual strategies and overlap with them. Low average correlation can coexist with large losses on the same day.

## Hosting a strategy or portfolio

[Contact James Kim, PhD](mailto:info@currentiq.app) to evaluate a complete strategy or portfolio at your desk’s proposed size. A smaller pilot requires its own execution and funding review.

Historical simulations do not establish achievable fills or future returns. [CurrentIQ](https://currentiq.app/)

[Daily commitments](commitments.csv) link simulated results to decisions recorded before the bidding cutoff. [How to verify](data/README.md#decision-verification)
