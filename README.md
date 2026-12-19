# Time-Series Momentum on Swiss-listed ETFs

A small, ongoing research project on trend-following allocation, inspired by
[Moskowitz, Ooi & Pedersen (2012), *Time series momentum*, JFE 104(2)](https://doi.org/10.1016/j.jfineco.2011.11.003).
Python, pandas, walk-forward backtest with a transaction-cost model and a benchmark.

> **Read this first.** This is a learning and research project, not a claim of a trading edge.
> On the short sample available, the strategy does **not** show a risk-adjusted improvement over a simple
> equal-weight benchmark. I report that on purpose: the point of the project is to
> practise testing a strategy honestly, not to show a good-looking curve.

## About

I am a physics Master's student at ETH Zurich (graduating May 2027) with a background in stochastic methods, Monte Carlo
simulation and statistical data analysis. I am looking for an internship or junior position in systematic investing or
quantitative research. This project is how I am teaching myself the finance side.

Contact: roman.krolzig@gmail.com

## Investment Universe

The strategy trades five liquid ETFs listed on the SIX Swiss Exchange:

| Ticker | Asset Class / Exposure |
| :--- | :--- |
| `ZGLD.SW` | Gold |
| `IWDC.SW` | Developed Markets Equities (CHF Hedged) |
| `CCCHA.SW` | Swiss Equities / Broad Exposure |
| `CSBGC7.SW` | Swiss Government Bonds |
| `EIMI.SW` | Emerging Markets Equities |

The notebook compares three portfolios:

1. **Base momentum strategy** – selects ETFs using recent performance and a trend filter.
2. **Momentum strategy with a machine-learning adjustment** – starts with the same idea, then uses two simple statistical models to adjust the selection and weights.
3. **Equal-weight benchmark** – invests the same amount in each of the five ETFs and holds them. This is a simple point of comparison.

The backtest starts with CHF 1,000 and uses historical adjusted prices. It begins after the first 252 trading days, which provide the history needed by the strategy. Signals are checked at month-end and trades are applied with a one-trading-day lag.

## How the base strategy works

The rules are deliberately straightforward:

- **Measure recent performance:** for each ETF, calculate its return over roughly 3, 6 and 12 months, then take the average of those three returns. This average is called the *momentum score*.
- **Check the trend:** an ETF is considered only if its latest price is above its 150-trading-day average and its momentum score is positive.
- **Choose up to three ETFs:** keep the three eligible ETFs with the highest momentum scores.

- **Set position sizes:** ETFs with lower recent volatility receive larger weights. 

- **Limit exposure:** no ETF can have more than 60% of the portfolio. The strategy also scales its invested amount down if estimated annualized portfolio volatility is above its 12% target. Any amount not invested remains in cash.


## Machine-learning adjustment

The optional second strategy replaces the base rules by ML models. It uses:

- **Logistic regression** to estimate whether an ETF's return over the next 21 trading days may be positive.
- **Ridge regression** to estimate the size of that return relative to recent volatility.
- A small set of price-trend and market indicators, including the VIX, EUR/CHF exchange rate and US 10-year yield.

These estimates adjust the weights of ETFs already eligible under the momentum rules. The adjustment is limited, and the 60% position cap and 12% volatility target are applied again. The models are trained on past observations.

## Backtest assumptions

- Historical adjusted prices are downloaded with `yfinance`.
- The strategy checks for new signals at month-end and applies them with a one-trading-day lag.
- Estimated transaction costs are **0.25% of portfolio turnover** (`COST_BPS = 0.0025`).
- The cash return is set to **0%** (`RISK_FREE_RATE = 0.0`).
- The equal-weight benchmark is rebalanced through price drift and does not have transaction costs deducted in this implementation. This means the comparison is not perfectly like-for-like.

## Results

The saved chart below shows the simulated value of CHF 1,000 and the drawdowns for the three portfolios. The test period shown by the plot is **17 August 2015 to 18 December 2026**.

![Backtest results: portfolio value and drawdown](backtest_results.png)

The notebook reports the following results:

| Portfolio | Ending value | Annualized return (CAGR) | Annualized volatility | Sharpe ratio | Maximum drawdown |
| --- | ---: | ---: | ---: | ---: | ---: |
| Base momentum | CHF 2,157.53 | 7.03% | 9.25% | 0.78 | -21.58% |
| Momentum + machine learning | CHF 2,073.83 | 6.66% | 9.45% | 0.73 | -19.81% |
| Equal-weight benchmark | CHF 2,000.11 | 6.32% | 10.11% | 0.66 | -19.89% |

