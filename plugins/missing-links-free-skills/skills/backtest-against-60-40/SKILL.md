---
name: backtest-against-60-40
description: "Use when you say \"backtest this\", \"would this have worked\" or \"test my portfolio\" before real money goes in. Runs the idea against a plain 60/40 stocks and bonds mix on QuantConnect or on price CSV files and says plainly which won. Not investment advice, not for live trading."
---

# Backtest against 60/40 first

Most ideas lose to a boring 60% stocks and 40% bonds mix. This finds out on paper, before it costs money.

## When to use
- You have a rule for buying, selling or rebalancing and want to know if it beats doing almost nothing.
- Someone pitches you a strategy and you want a fair test.

## Not for
- Live trading or advice. Paper results only.
- Picking single stocks on a hunch. The idea must be written as rules first.

## What you need
1. Your idea in plain words.
2. Either the **QuantConnect** connector (Settings, Connectors, QuantConnect, sign in with a free account) or daily price CSVs for the funds involved. See [references/connectors.md](references/connectors.md).

## Steps
1. **Write the idea as rules.** What to hold, how much, when to rebalance, when to sell. No judgement calls left. Show the rules and wait for a yes.
2. **Write the benchmark.** Default 60% SPY (US stocks) and 40% AGG (US bonds), rebalanced monthly. Use local equivalents if the user prefers.
3. **Fix the test before seeing results.** Same start and end dates, at least 5 years, trading costs on (default 0.1% per trade). Sharpe uses a 0% risk-free rate unless the user gives one, and says so.
4. **Run both.** Use the template in [references/backtest-template.md](references/backtest-template.md).
5. **Report** for each: return a year, worst drop from a peak, Sharpe ratio, number of trades.
6. **Say who won** in one sentence. If the idea does not beat 60/40 on return per unit of risk, it does not go live.
7. **Verify** the run is reproducible. Re-run once with the same inputs and check that the numbers match.

```text
            Return/yr  Worst drop  Sharpe  Trades
Your idea     6.1%       17.0%      0.23     212
60/40        10.0%       22.1%      0.45      84
Verdict: 60/40 wins on return per unit of risk. Do not go live.
```

## Rules
- Never tune the idea until it wins. That is curve fitting.
- One idea per test.

## Examples
**Input:** "Test an all-weather mix rebalanced monthly against 60/40 since 2018."
**Output:** The rules table, both result rows, and a one-line verdict like the block above.

**Input:** "My friend says buy the top 3 momentum ETFs each month."
**Output:** Rules written out for a yes first, then the test, and the honest verdict whichever way it goes.

See [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when rules are confirmed before the run, the benchmark is the same period, and the verdict is stated plainly.
