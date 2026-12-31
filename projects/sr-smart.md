# SR Smart

A research platform for trading ideas. It searches years of market data, tests what it finds, and tries to prove each idea wrong before it is trusted.

## What it does

- **Charts and replay** for indices, options and commodities, including expired contracts
- **Strategy builder and backtester** that replays trades on 1-minute data
- **Automated search** that explores many ideas in the background and remembers what failed
- **Trade journal and dashboard** with win rate, risk-reward, drawdown and equity curve

## How it guards against false results

- Ideas are chosen on one period and judged on another they have not seen
- Results are compared with similar trades taken without the signal, to check for luck
- Brokerage, taxes and slippage are included
- Ideas with too few trades are marked as unproven

## Engineering

- Node.js and Express, with parallel workers for heavy searches
- More than 100 automated test files
- Limits on memory use and data requests, so long searches can run beside normal work

*The source code, search methods and settings are private.*

[← Back to profile](../README.md)
