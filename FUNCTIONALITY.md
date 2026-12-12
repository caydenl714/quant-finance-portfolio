# What the programs do

This page describes the behavior of five research programs without publishing their implementation. Each study is an experiment in a controlled setting, with explicit assumptions and measurements. The source code, tests, scripts, and configuration files remain private.

## 1. European option pricing and hedging

**Inputs:** An option type (call or put), stock price, strike, time to expiration, interest rate, dividend yield, volatility, numerical budget, and hedge settings.

**Functions and behavior:**

- Compute a reference European option price and sensitivities (Greeks) using the Black–Scholes–Merton model.
- Estimate the same price with a Cox–Ross–Rubinstein tree and Monte Carlo simulation, including antithetic sampling.
- Compare numerical error, uncertainty, and computation time as the budget changes.
- Simulate a short option position with a delta hedge that rebalances at selected frequencies. Track stock trades, cash financing, fees, and terminal profit or loss.
- Change realized volatility during a simulated path while keeping the hedge's pricing assumption fixed, then compare the resulting hedge error.

**Outputs:** Price comparisons, convergence and interval-coverage measurements, hedge profit and loss summaries, and figures. The simulations assume the stated stock-price process and execution rules.

## 2. Event-driven pairs research

**Inputs:** Two price series, a formation and evaluation schedule, strategy settings, and execution-cost assumptions.

**Functions and behavior:**

- Select and assess candidate pairs using information available in the development period.
- Form signals from deviations in a fitted spread, submit orders, and account for when those orders can actually fill.
- Track positions, cash, commissions, slippage, borrowing costs, dividends, and split adjustments.
- Compare the strategy with specified alternatives and evaluate it in a later, locked interval.
- Test how results change under a planted mean-reverting relationship, unrelated series, and a relationship that breaks.

**Outputs:** Trade and account records, fold-level returns, cost attribution, uncertainty estimates, and equity/drawdown figures. Synthetic controls do not establish a historical trading advantage.

## 3. Synthetic order book and market making

**Inputs:** A simulated stream of reference-price movements and orders, quote policy, inventory limits, and feed/order/message delays.

**Functions and behavior:**

- Maintain an order book with price and time priority; process submissions, cancellations, and executions.
- Deliver public market updates and private fill reports to a market maker with specified delays.
- Compare symmetric quoting with inventory-sensitive quoting across paired simulation seeds.
- Reserve inventory capacity for orders that may still fill, including orders awaiting cancellation.
- Attempt to flatten inventory through available order-book depth at the end, and separately report any unfilled residual position.

**Outputs:** Fills, inventory and cash paths, markouts, paired policy comparisons, terminal marked wealth, and figures. The simulated market is deliberately simplified and uncalibrated.

## 4. Cost-aware portfolio construction

**Inputs:** Simulated asset returns, lookback window, rebalance schedule, allocation constraints, and trading-cost assumptions.

**Functions and behavior:**

- Compare buy-and-hold equal weight, periodically rebalanced equal weight, inverse volatility, and minimum-variance allocations.
- Estimate covariance from past observations, including sample and shrinkage variants.
- Add an optional turnover penalty to discourage unnecessary changes in target weights.
- Size orders using prior information, apply next-open execution and cash constraints, and track actual holdings instead of assuming every target allocation fills.
- Compare return, realized volatility, drawdown, turnover, costs, cash exposure, and concentration across scenarios.

**Outputs:** Allocation and account histories, path-level metrics, sensitivity comparisons, and figures. The reported assets and return processes are synthetic in this study.

## 5. Streaming prediction under regime change

**Inputs:** A sequential feature stream, delayed outcomes, an estimator choice, and optional trading-cost settings.

**Functions and behavior:**

- Issue a forecast before the corresponding outcome becomes available, then update only when its label is released.
- Compare expanding, rolling, and exponentially weighted ridge models with a Huber-gradient online model and simple baselines.
- Select settings on development data and score later observations on a defined timeline.
- Evaluate forecast error under stationary conditions, abrupt and gradual changes, heavy tails, contaminated labels, and pure noise.
- Translate forecast signs into a simple long-or-flat trading rule, with orders placed at a later opening event and costs included.

**Outputs:** Forecast-error and adaptation measurements, state-size and processing-time comparisons, trading-account metrics, and figures. Lower forecast error does not necessarily imply better trading returns.

## Scope

These are computational research studies, not live brokerage systems. Descriptions here explain capabilities and experimental design; they do not make the software executable from this public repository. The reports and detailed numerical artifacts are not yet published here.
