# Strategy research: Expiry RR and Positional

Two rule-based strategies for NIFTY and SENSEX options. **Expiry RR** is built around expiry. **Positional** can hold trades overnight. Each trade has its risk set before entry.

![Cumulative backtested result in R](../assets/results.svg)

## Results after estimated costs

| | Expiry RR | Positional |
|---|---:|---:|
| Trades | 717 | 897 |
| Main period covered | 2021 to Dec 2026 | 2023 to Dec 2026 |
| Win rate | 59.4% | 46.9% |
| Average win | +1.69R | +2.40R |
| Average loss | −0.86R | −1.03R |
| Average win : average loss | 1.96 : 1 | 2.33 : 1 |
| Average result per trade | +0.65R | +0.58R |
| Profit factor | 2.86 | 2.06 |
| Total | +467R | +519R |
| Largest fall from a peak | 4.3R | 14.0R |

*1R is the amount risked on a trade. Profit factor is total gains divided by total losses.*

## Result by year

| Year | Expiry RR | Positional |
|---|---:|---:|
| 2020 (one trade each) | +2R | −1R |
| 2021 | +73R | no trades |
| 2022 | +63R | no trades |
| 2023 | +25R | +70R |
| 2024 | +115R | +159R |
| 2025 | +81R | +169R |
| 2026 | +108R | +123R |

Months that ended positive, out of months with trades: Expiry RR 63 of 65, Positional 42 of 43.

## How to read this

- **These are backtests, not live trading results.** Past trades were logged in SR Smart and replayed on historical prices.
- Costs are estimates: brokerage, taxes, exchange fees and slippage.
- Trades were logged after the event, so hindsight can make results look better than live trading would.
- More than one version of Positional was tested on past data, so its result may be flattered by the choice of version.
- Each strategy includes one trade from 2020, before its main period. In Positional, 49 journal entries without recorded prices are left out.
- Flat stretches on the chart, such as mid-2023, are months with no logged trades.
- The fall from a peak counts closed trades only, so open losses could have been larger.
- Nothing here is investment advice or a promise of future returns.

*Entry rules, exits, filters and settings are private.*

[← Back to profile](../README.md)
