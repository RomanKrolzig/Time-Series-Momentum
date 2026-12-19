# Time-Series Momentum on Swiss-listed ETFs

A small Python project that tests a simple, rules-based way of investing in a group of Swiss-listed ETFs. The idea is to give more weight to assets that have recently been doing well, while reducing exposure when their price trend is weak.

This is a learning project, not an investment recommendation or evidence that the strategy will work in the future. I have tried to keep the test transparent, including the periods when the strategies do not perform well.

## What the project does

The notebook compares three portfolios:

1. **Base momentum strategy** – selects ETFs using recent performance and a trend filter.
2. **Momentum strategy with a machine-learning adjustment** – starts with the same idea, then uses two simple statistical models to adjust the selection and weights.
3. **Equal-weight benchmark** – invests the same amount in each of the five ETFs and holds them. This is a simple point of comparison.

The backtest starts with CHF 1,000 and uses historical adjusted prices. It begins after the first 252 trading days, which provide the history needed by the strategy. Signals are checked at month-end and trades are applied with a one-trading-day lag.

## ETFs used

| Ticker | Exposure |
| --- | --- |
| `ZGLD.SW` | Gold |
| `IWDC.SW` | Developed-market equities, CHF hedged |
| `CCCHA.SW` | Broad commodities, CHF hedged |
| `CSBGC7.SW` | Swiss government bonds (3–7 year range) |
| `EIMI.SW` | Emerging-market equities, CHF hedged |

## How the base strategy works

The rules are deliberately straightforward:

- **Measure recent performance:** for each ETF, calculate its return over roughly 3, 6 and 12 months, then take the average of those three returns. This average is called the *momentum score*.
- **Check the trend:** an ETF is considered only if its latest price is above its 150-trading-day average and its momentum score is positive.
- **Choose up to three ETFs:** keep the three eligible ETFs with the highest momentum scores. If fewer than three qualify, the remaining money stays in cash.
- **Set position sizes:** ETFs with lower recent volatility receive larger weights. This is called inverse-volatility weighting; in plain language, it avoids automatically giving the bumpiest ETF the largest allocation.
- **Limit exposure:** no ETF can have more than 60% of the portfolio. The strategy also scales its invested amount down if estimated annualized portfolio volatility is above its 12% target. Any amount not invested remains in cash.

Volatility is a measure of how much returns have tended to move around. It is not a measure of the maximum possible loss.

## Machine-learning adjustment

The optional second strategy adds a small prediction step to the base rules. It uses:

- **Logistic regression** to estimate whether an ETF's return over the next 21 trading days may be positive.
- **Ridge regression** to estimate the size of that return relative to recent volatility.
- A small set of price-trend and market indicators, including the VIX, EUR/CHF exchange rate and US 10-year yield.

These estimates adjust the weights of ETFs already eligible under the momentum rules. The adjustment is limited, and the 60% position cap and 12% volatility target are applied again. The models are trained on past observations; they are not a guarantee or reliable forecast of future returns.

## Backtest assumptions

- Historical adjusted prices are downloaded with `yfinance`.
- The strategy checks for new signals at month-end and applies them with a one-trading-day lag.
- Estimated transaction costs are **0.25% of portfolio turnover** (`COST_BPS = 0.0025`).
- The cash return is set to **0%** (`RISK_FREE_RATE = 0.0`).
- The equal-weight benchmark is rebalanced through price drift and does not have transaction costs deducted in this implementation. This means the comparison is not perfectly like-for-like.

## Results

The saved chart below shows the simulated value of CHF 1,000 and the drawdowns for the three portfolios. The test period shown by the notebook is **17 August 2015 to 18 December 2026**.

![Backtest results: portfolio value and drawdown](backtest_results.png)

The notebook reports the following results:

| Portfolio | Ending value | Annualized return (CAGR) | Annualized volatility | Sharpe ratio | Maximum drawdown |
| --- | ---: | ---: | ---: | ---: | ---: |
| Base momentum | CHF 2,157.53 | 7.03% | 9.25% | 0.78 | -21.58% |
| Momentum + machine learning | CHF 2,073.83 | 6.66% | 9.45% | 0.73 | -19.81% |
| Equal-weight benchmark | CHF 2,000.11 | 6.32% | 10.11% | 0.66 | -19.89% |

A few terms in the table:

- **Annualized return (CAGR):** the average yearly growth rate over the full test period, expressed as a compounded rate.
- **Annualized volatility:** how much the portfolio's daily returns varied, converted to a yearly figure.
- **Sharpe ratio:** a rough measure of return relative to the variability of returns. Higher is generally better, but it should not be used on its own.
- **Maximum drawdown:** the largest peak-to-trough fall in portfolio value during the test.

In this particular historical test, the base momentum strategy finished with the highest value and Sharpe ratio of the three. The machine-learning version did not improve on the base strategy. The differences are modest, and one historical test is not enough to establish that either strategy has a lasting advantage.

## Running the notebook

Open `python_time_series_momentum.ipynb` in Jupyter Notebook or JupyterLab and run the cells from top to bottom. The notebook needs internet access to download price data. Its main Python packages are:

- `pandas` and `numpy` for data handling and calculations
- `yfinance` for historical market data
- `matplotlib` for the chart
- `scikit-learn` for the machine-learning models

The chart is saved as `backtest_results.png` when the backtest cell runs. Results may change when the data provider updates historical prices or when the notebook is run at a later date.

## Limitations

- This is a historical simulation, not a live trading record.
- Historical performance does not predict future performance.
- The results depend on the chosen ETFs, date range, data source and assumptions about costs and execution.
- The benchmark does not include transaction costs in this implementation, while the two strategies do.
- The model and strategy choices are exploratory and have not been independently validated.

**Overall:** this project is mainly an exercise in building, testing and explaining a systematic investment idea. It should not be used on its own to make investment decisions.
