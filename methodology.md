# ERCOT Virtual · Methodology

[Results](README.md) · [Investor brief](investor-brief.pdf) · [CSV definitions](data/README.md)

**Simulation · January 1, 2023 – December 26, 2026**. These results replace the previous reporting format. Changes to strategy selection, sizing, clearing and charges make earlier series unsuitable for splicing into this record.

## Market inputs and coverage

A cleared demand bid buys at the day-ahead price and sells at the real-time price. A cleared supply offer sells day-ahead and buys back in real time. The simulation applies these differences to the awarded quantities before subtracting the modeled charges. Strategies may include hedges in the opposite direction.

- **Balanced** — Uses both day-ahead purchases and sales. Partial awards can leave a directional position.
- **Long** — Focuses on buying day-ahead where real-time prices are expected to be higher.
- **Short** — Focuses on selling day-ahead where real-time prices are expected to be lower.

Each hourly simulation nets sales against purchases for the seller charge. The account also includes bid charges and monthly debt allocations. Bid credit depends on a factor derived from earlier clearing values. Seller assessments, debt rates and participant credit terms are estimates. Impact is estimated from October 2026 for portfolios and from October 26 for individual strategies. Actual seller charges may vary. From December 19, the Long sizing calculation uses recovered credit inputs. Replaying the two preceding dates with those inputs changed some quantities. Prior results are preserved.

Price impact is the modeled change in clearing price caused by the submitted orders. A portfolio is evaluated as one account, including interacting orders and common charges. Its results cannot be reproduced by adding the component returns. Historical market data cannot establish actual incremental fills, participant-specific credit terms or final invoices.

## Capital and return

For the reference size, operating funding is the greater of a $1M planning floor and peak modeled collateral plus the shortfall from the high-water mark of settled cash before final liquidation. The risk reserve is twice the observed maximum trading drawdown. The floor is a study assumption, not a universal exchange minimum. Funding uses full-history information and may understate future needs.

| Choice | Operating | Reserve | Funding | Adverse P&L / year | Adverse Sharpe | Adverse ROC |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Balanced | $1,621,671 | $318,142 | $1,939,813 | $523,416 | 2.32 | 25.06% |
| Balanced + Long | $2,761,689 | $513,741 | $3,275,430 | $613,244 | 1.95 | 17.20% |
| Long + Short | $2,656,837 | $642,332 | $3,299,170 | $623,058 | 1.84 | 16.89% |
| Long | $1,000,000 | $198,709 | $1,198,709 | $244,172 | 1.56 | 17.46% |
| Short | $1,966,934 | $483,310 | $2,450,243 | $440,658 | 1.53 | 16.80% |

Annualized trading ROC equals average daily trading P&L times 365 divided by modeled funding. Calendar returns use each period’s actual P&L over that same fixed denominator. Figures exclude interest, financing, business overhead, taxes, management fees and partner compensation. The adverse sensitivity uses a funding denominator at least as large as the reference case.

A hosted pilot requires a separate replay with the desk’s budget, trade increments, fees and credit terms. Any arrangement to share losses requires separate written terms.

## Selection and risk

The strategies were developed with knowledge of 2023–2026. We evaluated three individual strategies and four combinations. This page shows selected results, including at most two portfolios. The selection favors historical winners. The record provides no independent test of future profitability.

At selection, each calendar segment had to be profitable, as did the full record without its five largest daily gains. Maximum drawdown and worst daily loss could not exceed 20% and 10% of modeled funding. We also checked submission counts and required an adverse Sharpe of at least 1.0 and adverse trading ROC of at least 15%. The adverse scenario models reduced market depth and weaker trading results. It is a sensitivity test, not a loss bound.

The original choices were ordered by the geometric mean of ordinary and adverse Sharpe and trading ROC. Sharpe equals mean daily trading P&L divided by its sample standard deviation times the square root of 365. It includes zero days and does not adjust for serial correlation. Maximum drawdown is the largest decline in cumulative P&L from the preceding high, including a zero opening balance. Correlations use daily P&L on matching dates.

## Recent results

Estimated price response and market charges apply to 2026-12-26.

Orders for 2026-12-26 were reconstructed after the cutoff. These dates do not establish on-time decisions.

