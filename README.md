# Trading Bot Learning Project

A Python learning project for developing, testing, and eventually paper-trading a rules-based strategy.

## Current status

The files `day_01.py` through `day_11.py` and `main.py` are the original learning prototype. They use synthetic OHLCV candles to practise:

- breakout and volume logic
- RSI, EMA, and MACD calculations
- ATR-based trade levels
- combining conditions into a signal

These files are retained as the Phase 1 learning record. They are not suitable for live trading. The findings from reviewing them are recorded in [docs/phase1_code_audit.md](docs/phase1_code_audit.md).

## Revised target

The next version is an intraday research system for Interactive Brokers:

- initial research universe: liquid large-cap shares
- later extension: liquid UCITS ETFs, tested separately by venue and session
- bar size: 15 minutes
- holding period: minutes to hours
- research and paper trading only
- no leverage, short selling, overnight positions, or live automated orders

The initial strategy hypothesis and validation gates are documented in [docs/ibkr_intraday_spec.md](docs/ibkr_intraday_spec.md).

## Development path

1. Trading and market-structure foundation
2. Reproducible strategy specification
3. Historical-data and session model
4. Cost-aware backtesting
5. Out-of-sample robustness testing
6. Read-only Interactive Brokers data connection
7. Paper-order execution with safeguards
8. Formal review before any small live experiment

No live deployment is authorised by this repository.
