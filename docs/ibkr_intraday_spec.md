# IBKR Intraday Research Specification v0.1

**Status:** Research baseline  
**Broker target:** Interactive Brokers  
**Live trading:** Prohibited at this stage  
**Weekly development capacity:** Approximately five hours

## 1. Purpose

Build a small, understandable intraday research system and determine whether one explicit trading hypothesis has evidence of an edge after realistic costs. The purpose is not to maximise the number of indicators or produce attractive results on synthetic data.

The original indicator functions in `main.py` remain useful learning exercises, but the revised system must separate data, signals, risk, execution, and evaluation.

## 2. Initial market scope

The first validation cycle will use a small universe of highly liquid, large-cap shares on one market and during one regular trading session.

UCITS ETFs will be added only after the equity baseline works. They must be evaluated separately because listings, currencies, trading hours, spreads, liquidity, and market-data subscriptions can differ by venue.

### Initial constraints

- 15-minute, timezone-aware OHLCV bars
- regular trading hours only
- long-only
- no leverage or borrowing
- no short selling
- no overnight positions
- maximum one entry per symbol per session
- maximum two simultaneous positions

## 3. Baseline hypothesis

> A liquid large-cap share that closes above its first 30-minute trading range, while trading above session VWAP and with elevated volume, has positive intraday continuation expectancy after costs.

This is a hypothesis to falsify, not an assertion that the strategy is profitable.

## 4. Baseline rules

### Opening range

- Construct the opening range from the first two completed 15-minute bars.
- The range high and low must use only information available at that time.

### Entry

Enter long on the next eligible completed 15-minute bar when all conditions hold:

1. The close is above the opening-range high.
2. The close is above the session VWAP calculated through that bar.
3. Bar volume is greater than the median volume of the preceding 20 completed bars.
4. No position has already been opened in that symbol during the session.
5. Entry is not attempted during the final 90 minutes of the regular session.

The backtest must model entry no earlier than the next bar to prevent look-ahead bias.

### Exit

- Initial protective stop: one 14-bar ATR below entry.
- Initial profit target: two times initial risk above entry.
- Time exit: close any remaining position before the final regular-session bar.
- Stop and target collisions inside the same bar must be resolved conservatively.

### Deferred indicators

RSI, MACD, EMA, and ADX are excluded from the baseline. Each may later be tested individually against the baseline using out-of-sample data. They must not be added simultaneously as an untested indicator stack.

## 5. Research risk limits

These are paper-research defaults, not promises of safety:

- risk per trade: 0.25% of simulated account equity
- maximum aggregate open risk: 0.50%
- daily loss stop: 0.75%
- maximum two simultaneous positions
- reject orders with missing, stale, or malformed market data
- reject duplicate orders
- manual kill switch required before paper execution

Borrowed funds and margin are outside the project scope.

## 6. Backtest requirements

The engine must account for:

- IBKR commissions applicable to the selected account and venue
- bid/ask spread, not close-price fills
- configurable slippage
- a stress test using twice the base spread/slippage assumption
- exchange calendars, holidays, daylight-saving changes, and early closes
- splits and other relevant corporate actions
- missing or duplicated bars
- next-bar execution and conservative same-bar stop/target handling
- rejected or unfilled orders

### Required outputs

- number of trades
- win rate
- average win and average loss
- expectancy per trade
- profit factor
- maximum drawdown
- volatility and downside deviation
- exposure time
- turnover and total trading costs
- results by symbol, month, and market regime
- equity curve and drawdown series

## 7. Validation protocol

1. Freeze the baseline rules before inspecting final results.
2. Separate development and untouched out-of-sample periods.
3. Test parameter neighbourhoods rather than one optimised value.
4. Perform walk-forward evaluation.
5. Confirm that results are not produced by one symbol, month, or exceptional trade.
6. Repeat the test with doubled execution costs.
7. Record failed experiments as well as successful ones.

### Gate to IBKR paper execution

The strategy may advance only if it:

- remains positive after estimated costs in untouched data
- remains positive under the doubled-cost stress test
- has tolerable drawdown under the stated paper-risk limits
- shows reasonably stable results across symbols and periods
- contains no known data leakage or fill-model defect

Passing this gate permits paper trading only.

## 8. Proposed code structure

```text
src/
  data/
    bars.py
    calendars.py
  strategy/
    opening_range.py
    indicators.py
  risk/
    sizing.py
    limits.py
  backtest/
    engine.py
    fills.py
    metrics.py
  broker/
    interface.py
    ibkr_data.py
    ibkr_paper.py
tests/
  unit/
  integration/
config/
  research.yaml
```

The strategy and risk modules must not depend directly on the IBKR client. The same logic should run in backtests and paper trading.

## 9. Ten-week programme at five hours per week

| Week | Study | Project work |
|---|---|---|
| 1 | Equity market structure and order lifecycle | Freeze this specification and audit the original code |
| 2 | Risk, expectancy, drawdown, and backtest bias | Create project structure and unit tests |
| 3 | Sessions, timestamps, OHLCV, and corporate actions | Build data validation and session handling |
| 4 | Spreads, slippage, commissions, and fill uncertainty | Build the cost-aware fill model |
| 5 | Backtest interpretation | Run the frozen baseline |
| 6 | Overfitting and out-of-sample testing | Walk-forward and cost-stress tests |
| 7 | IBKR TWS API: contracts and market data | Add a read-only data adapter |
| 8 | IBKR orders, states, and error handling | Add a paper-only order adapter |
| 9 | Operational risk and monitoring | Add logging, reconciliation, and kill switch |
| 10 | Evidence review | Decide whether extended paper observation is justified |

After Week 10, any qualifying strategy must remain in paper trading for an extended observation period before a live decision.

## 10. Initial learning resources

Start with the official Interactive Brokers material:

- [Introduction to U.S. Equity Market Structures](https://www.interactivebrokers.com/campus/trading-course/iex-introduction-to-u-s-equity-market-structure-course/)
- [TWS for Beginners](https://www.interactivebrokers.com/campus/trading-course/tws-for-beginners/)
- [Python TWS API](https://www.interactivebrokers.com/campus/trading-course/python-tws-api/)
- [Paper Trading Account](https://www.interactivebrokers.com/campus/glossary-terms/paper-trading-account/)

A paid course should be considered later only if it adds rigorous backtesting, statistical validation, and risk-management material not covered by these resources.
