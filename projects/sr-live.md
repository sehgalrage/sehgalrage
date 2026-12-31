# SR Live

A trading terminal for Indian index options and MCX commodities. It connects to brokers, shows live charts, and places and manages real orders.

## What it does

- **Charts and orders in one place.** Trades can be planned, placed and adjusted from the chart.
- **Manages a trade after entry.** Stops, targets, partial exits and overnight protection are handled by the terminal.
- **Works with several brokers.** One order layer sits over different broker APIs.
- **Live and paper modes.** New ideas can run without real money first.
- **Trade journal and alerts.** Closed trades are recorded, and Telegram messages report important events.

## Engineering

- Node.js and Express server with a plain JavaScript front end
- Runs on an AWS Linux server, reached over a private network
- Automated test suite (187 tests in December 2026), run on a separate copy that never touches live orders
- Careful releases: staged copy, backup, file comparison, tests, then a restart outside market hours

## A problem I solved

The live price feed once showed "connected" but sent no prices. The cause was a broker library that kept using the previous day's login. The fix, covered by new automated tests, gives each login a fresh connection, adds a watchdog that rebuilds a silent feed, and blocks entries on signals that arrive late.

*The source code is private because the terminal trades real money.*

[← Back to profile](../README.md)
