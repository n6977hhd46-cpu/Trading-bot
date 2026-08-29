# Phase 1 Code Audit

**Reviewed branch:** `main`  
**Reviewed files:** `main.py`, `day_08.py`, `day_09.py`, `day_10.py`, and `day_11.py`

## What the prototype already demonstrates

- constructing and reading OHLCV candle dictionaries
- breakout and volume conditions
- RSI, EMA, MACD, true range, and ATR calculations
- combining several Boolean conditions into a buy signal
- producing indicative entry, stop, and target levels

This is useful Python practice and should remain intact as the Phase 1 learning record.

## Correctness findings

### 1. `day_11.py` is not self-contained

The file calls:

```python
atr = calculate_atr(candles, period=14)
```

but does not define or import `candles`. Running the file by itself will raise `NameError`.

### 2. Reward-multiplier output and target calculation disagree

`calculate_trade_levels(candles, reward_multiplier=2)` stores and reports a default multiplier of 2, but calculates:

```python
take_profit = entry_price + (atr * 3)
```

The target therefore does not use `reward_multiplier`, and it is not necessarily two times the actual risk between entry and stop.

### 3. The breakout definition is unsuitable for the chosen intraday hypothesis

`get_previous_high()` compares the latest close with the maximum high of every preceding synthetic candle. The revised strategy needs a session identifier and a specifically defined first-30-minute opening range.

### 4. The volume comparison ignores intraday seasonality

The latest bar is compared with the average of all preceding bars. Intraday volume commonly varies substantially by time of day. The production research model will need a defensible time-aware comparison or a deliberately frozen rolling rule.

### 5. Synthetic candles strongly favour the signal

Most candles in `main.py` rise steadily in price and volume before the final breakout. This verifies that functions can return `True`, but it cannot estimate performance or expose many failure modes.

### 6. Indicator functions are tightly coupled to one script

Data, indicator calculations, signal composition, trade levels, and terminal output all live together. This prevents the same strategy from being exercised consistently by unit tests, a backtester, and an IBKR paper adapter.

## Missing capabilities for intraday research

- timestamps and time zones
- session and exchange-calendar handling
- multiple symbols
- bid/ask or spread data
- commissions and slippage
- position sizing from account risk
- cash, positions, and portfolio state
- order and fill state
- historical trade loop
- performance metrics and drawdown
- data-quality validation
- automated tests
- logging, reconciliation, and a kill switch

## Refactoring decision

Do not patch live connectivity into `main.py`. Preserve the existing lessons and build the revised implementation under `src/` with tests. The first implementation milestone is a deterministic strategy module plus unit tests using timestamped 15-minute fixture data. Broker connectivity comes only after the backtest and validation gates in `ibkr_intraday_spec.md`.
