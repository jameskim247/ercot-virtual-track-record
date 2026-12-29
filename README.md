# CurrentIQ · ERCOT Virtual Trading

These strategies buy and sell day-ahead energy at Texas hubs and other settlement points for real-time settlement.

**Simulated results · January 1, 2023 – December 28, 2026 · 1,458 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Balanced](data/strategies/balanced/daily.csv)** | $1.02M | 3.94 | 52.7% | -8.2% | -$126K | 41 / 48 |
| **[Balanced + Long](data/portfolios/balanced-long/daily.csv)** | $1.48M | 4.12 | 45.3% | -7.8% | -$155K | 44 / 48 |
| [Long + Short](data/portfolios/long-short/daily.csv) | $1.58M | 4.14 | 47.8% | -9.7% | -$185K | 42 / 48 |
| [Long](data/strategies/long/daily.csv) | $603K | 3.32 | 50.3% | -8.3% | -$52K | 40 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.08M | 3.36 | 44.0% | -9.9% | -$156K | 42 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

**Included in the record** · December 1–28 · Balanced -$40,018.

![Cumulative simulated trading P&L and drawdown for Balanced and Balanced + Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 28 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,199,066 | $984,338 | $1,192,596 | $710,052 | $4,086,052 |
| Balanced + Long | $1,574,788 | $1,813,713 | $1,514,889 | $1,023,530 | $5,926,921 |
| Long + Short | $1,675,147 | $1,997,720 | $1,540,210 | $1,085,705 | $6,298,782 |
| Long | $530,045 | $1,030,979 | $460,108 | $389,002 | $2,410,134 |
| Short | $1,256,693 | $1,114,315 | $1,185,838 | $746,393 | $4,303,239 |

Dollar results cover only the dates shown. Individual years are not annualized. Price impact is modeled for strategies and portfolios. Actual seller charges may vary. Some Long orders use recovered credit inputs. A repeat calculation changed some quantities.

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

[Daily IDs](data/decisions.csv) · [How to verify a result](data/README.md#decision-verification)
