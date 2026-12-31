# SR Live: my trading terminal

I designed SR Live to place trades and manage their risk in live markets, for Indian index options and MCX commodities. It can send real orders or run in paper mode.

## What I use it for

- **Planning trades from the chart**, with entry, stop and target set together
- **Managing open trades** with stops, targets and partial exits
- **Protecting overnight positions** when the market is closed
- **Trying ideas on paper** before risking money
- **Reviewing trades** in a journal, with alerts for important events

## Risk lessons built into it

- **Late signals are skipped.** If data is slow, an old signal should not become a new trade.
- **A connected price feed can still be silent.** The terminal checks that prices are really arriving.
- **Changes wait for the market to close.** They are tested on a separate copy that cannot send real orders.

## My role

I set the trading workflow and the risk rules. The code was written with AI tools.

*The source code is private because the terminal can trade real money.*

[← Back to profile](../README.md)
