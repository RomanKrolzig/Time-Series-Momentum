# Time-Series Momentum on Swiss-listed ETFs

A small, ongoing research project on trend-following allocation, inspired by
[Moskowitz, Ooi & Pedersen (2012), *Time series momentum*, JFE 104(2)](https://doi.org/10.1016/j.jfineco.2011.11.003).
Python, pandas, walk-forward backtest with a transaction-cost model and a benchmark.

> **Read this first.** This is a learning and research project, not a claim of a trading edge.
> On the short sample available, the strategy does **not** show a risk-adjusted improvement over a simple
> equal-weight benchmark. I report that on purpose: the point of the project is to
> practise testing a strategy honestly, not to show a good-looking curve.


## Strategy specification

1. **Universe:** `ZGLD.SW` (gold), `IWDC.SW` (MSCI World, CHF hedged), `VAGX.SW` (global aggregate bonds, CHF hedged),
   `CCCHA.SW` (broad commodities, CHF hedged).
2. **Momentum score:** average of the 3-, 6- and 12-month returns (63, 126, 252 trading days).
3. **Eligibility:** score > 0 **and** price above its 200-day simple moving average.
4. **Selection:** the top `N = 2` eligible assets by score, equal weight. If only one asset qualifies it receives
   100%; if none qualifies the portfolio is in cash. Cash earns 0%.
5. **Rebalancing:** on the last trading day of each month, using closing prices of that day. The new weights earn the
   returns from the *next* trading day onward.
6. **Costs:** 25 bps multiplied by turnover, where turnover is the sum of absolute weight changes.
7. **Benchmark:** 1/4 in each asset with constant weights and no costs. This slightly favours the benchmark, since the
   strategy pays costs and the benchmark does not.
8. **Metrics:** CAGR, annualised volatility (daily standard deviation x sqrt(252)), maximum drawdown, and
   "Sharpe" = CAGR / volatility with a 0% risk-free rate. This is a simplification: it uses the geometric
   return and ignores the risk-free rate.

## About

I am a physics Master's student at ETH Zurich (graduating May 2027) with a background in stochastic methods, Monte Carlo
simulation and statistical data analysis. I am looking for an internship or junior position in systematic investing or
quantitative research. This project is how I am teaching myself the finance side.

Contact: roman.krolzig@gmail.com
