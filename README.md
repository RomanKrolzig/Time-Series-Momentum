# Time-Series Momentum on Swiss-listed ETFs

A small, ongoing research project on trend-following allocation, inspired by
[Moskowitz, Ooi & Pedersen (2012), *Time series momentum*, JFE 104(2)](https://doi.org/10.1016/j.jfineco.2011.11.003).
Python, pandas, walk-forward backtest with a transaction-cost model and a benchmark.

> **Read this first.** This is a learning and research project, not a claim of a trading edge.
> On the short sample available, the strategy does **not** show a risk-adjusted improvement over a simple
> equal-weight benchmark (see [Results](#results)). I report that on purpose: the point of the project is to
> practise testing a strategy honestly, not to show a good-looking curve.

## Summary for reviewers

| | |
|---|---|
| **Question** | Does a simple trend/momentum rule add value over buy-and-hold for a Swiss retail-sized CHF portfolio? |
| **Method** | Monthly rebalanced long-only allocation: blended 3/6/12-month momentum, 200-day moving-average filter, top 2 of 4 assets |
| **Data** | Daily prices of four SIX-listed ETFs (gold, global equities CHF-hedged, global bonds CHF-hedged, broad commodities CHF-hedged), via Yahoo Finance |
| **Discipline** | Signal at date *t* uses only data up to *t*; positions earn the *next* day's return; costs charged on turnover |
| **Result** | 2022-09 to 2026-12: CAGR 8.8% vs 7.4% for the benchmark, but a *lower* Sharpe ratio (0.83 vs 0.92). Not distinguishable from the benchmark on four years of data |
| **Status** | Ongoing. Next steps: statistical tests, sensitivity analysis, a more faithful replication of the paper (futures, long/short, volatility targeting), ML signals with proper walk-forward validation |

## How this relates to the paper

Moskowitz, Ooi & Pedersen show that the sign of an asset's own past 12-month excess return predicts its next-month
return across 58 liquid futures. Their strategy goes long or short each contract and sizes every position to a
40% annual volatility target (Sec. 4.1, Eq. 5 of the paper).

**What I took from it:** the idea of using an asset's own past return (time-series momentum, as opposed to ranking
assets against each other), the 12-month look-back, monthly rebalancing, and the habit of checking a strategy
against a passive benchmark.

**What is different, and why this is *not* a replication:**

| Paper | This project (so far) |
|---|---|
| 58 futures, 1985-2009 | 4 ETFs, 2022-2026 (limited by the youngest ETF's history) |
| Long and short | Long-only (a retail account in ETFs cannot short) |
| Each position scaled to 40% volatility | Equal weight across the top 2 assets |
| Signal: sign of the 12-month return | Signal: blended 3/6/12-month return + 200-day moving average filter |
| Gross returns | A flat 25 bps cost per unit of turnover |

A faithful replication with futures is on the roadmap below. Until then, please read the results as those of a
different, simpler strategy that borrows the paper's core idea.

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

### How look-ahead bias is avoided

The signal function only ever receives `prices.iloc[: i + 1]`, i.e. data up to the rebalancing day. Weights chosen at
the close of day *i* are applied to the return from day *i* to day *i+1*. [If you have added a unit test for this,
link it here.]

## Results

Sample: 2022-09-12 to 2026-12-17 (about 4.25 years, roughly 50 monthly rebalances), starting capital 1,000 CHF.

| | Final value | CAGR | "Sharpe" | Max drawdown |
|---|---:|---:|---:|---:|
| Top-2 momentum + 200-day filter | 1,433 CHF | 8.83% | 0.83 | -10.8% |
| 1/4 equal-weight benchmark | 1,356 CHF | 7.43% | 0.92 | -10.9% |

![Growth and drawdown](results/growth_and_drawdown.png) <!-- add the figure from the notebook -->

**How I read this**

- The strategy earned about 1.4 percentage points more per year, but it also took more risk. The implied volatilities
  are roughly 10.6% (strategy) and 8.1% (benchmark), so the risk-adjusted result is *worse*, not better.
- Four years is one market regime. The standard error of an annualised Sharpe ratio over a sample this short is
  roughly 0.5, so the 0.09 difference between the two numbers says nothing. I have not run a formal test yet
  (planned: paired bootstrap of the Sharpe difference).
- The live signal at the time of writing is [fill in: e.g. "100% cash, no asset passes the filter"]. This is an
  output of the model, not a recommendation.

## Limitations (known, and mostly to be addressed)

- **Short sample, one regime.** The youngest ETF limits the common history.
- **Hindsight in the universe.** I picked ETFs that exist and are tradable for me today. A different choice of
  four assets could give a different answer.
- **Parameters.** [State honestly: e.g. "The look-backs (3/6/12 months), the 200-day filter and N = 2 were chosen
  before running the backtest and have not been tuned" **or** "I tried X variants; all are reported in the sensitivity
  table".] Choosing the best of many variants and reporting only that one would overstate the result.
- **Cost model.** A flat 25 bps ignores bid-ask spreads, tracking differences and account minimums. For very small
  accounts, fixed fees can matter much more than 25 bps.
- **Cash earns 0%,** and CHF-hedged ETFs carry a hedging cost that is only partly visible in their prices.
- **Benchmark** is constant-weight, i.e. implicitly rebalanced daily at zero cost.

## Roadmap

- [ ] More benchmarks, including an ablation without the trend filter (inverse-volatility weights, always invested)
      and a single world-equity ETF
- [ ] Paired bootstrap confidence interval for the Sharpe difference; sub-period results
- [ ] Full sensitivity grid (look-back, N, filter length), reported in full, not only the best cell
- [ ] Faithful replication of the paper on futures: long/short, 40% volatility target per instrument, equal-weighted
      portfolio, with look-ahead tests
- [ ] ML signals (regularised logistic regression, gradient boosting) with expanding-window walk-forward validation,
      evaluated on **net-of-cost** Sharpe rather than accuracy. With about 100 monthly observations per asset,
      accuracy differences of a few percentage points are noise, so I will report confidence intervals
- [ ] Unit tests for timing (no look-ahead) and for the cost model

## Reproducing the results

```bash
git clone https://github.com/RomanKrolzig/Time-Series-Momentum.git
cd Time-Series-Momentum
pip install -r requirements.txt     # numpy, pandas, matplotlib, yfinance
jupyter notebook                    # open the notebook and run all cells
```

Prices come from Yahoo Finance and can change slightly over time (adjustments, corrections), so numbers may differ in
the last decimals. [Add the date of the data download used for the table above.]

## Questions I expect

**Why only four ETFs?** They are the instruments a Swiss retail investor can buy in CHF at low cost. The price is a
short history and a small cross-section. The futures replication is meant to fix that.

**Is the result significant?** No. See above.

**Why long-only?** Shorting is not available in the account type this project is aimed at. The paper's long/short
results are therefore *not* what I test here.

**Is this traded with real money?** [Answer plainly. For example: "No, this is a paper exercise." or "Yes, since
[date], with [amount]; the live record is too short to mean anything."]

## About

I am a physics Master's student at ETH Zurich (graduating May 2027) with a background in stochastic methods, Monte Carlo
simulation and statistical data analysis. I am looking for an internship or junior position in systematic investing or
quantitative research. This project is how I am teaching myself the finance side.

Contact: roman.krolzig@gmail.com · [LinkedIn link]

*Disclaimer: for educational purposes only; not investment advice. Past performance in a backtest says little about
future results.*