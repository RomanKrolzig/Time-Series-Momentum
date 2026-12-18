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

*Note: Transaction costs are modeled at **25 bps (0.25%)** per trade (`COST_BPS`).*

---

## Strategy Methodology

### 1. Base Strategy (`calculate_target_weights`)
The core allocation engine follows a disciplined, rules-based momentum and risk-parity approach:
* **Momentum Ranking:** Assets are ranked by an equally weighted average of their **3-month, 6-month, and 12-month** returns.
* **Trend Filter:** Only assets trading above their **150-day Simple Moving Average (SMA)** are eligible for investment. Assets below their 150-day SMA are excluded (allocating to cash if fewer than 3 assets qualify).
* **Selection:** The **top 3** qualifying assets are selected.
* **Position Sizing:** Selected assets are weighted using **inverse-volatility weighting** to balance risk contributions.
* **Risk Constraints:**
  * **Single-Asset Cap:** Maximum weight of **60%** per ETF.
  * **Volatility Target:** Portfolio exposure is scaled to a **30% annualized volatility target**, with any unallocated weight held in cash.

### 2. Machine Learning Overlay (`calculate_ml_adjusted_weights`)
An optional ML layer tilts the base strategy's active weights based on short-term predictive signals:
* **Model:** Multi-output **Ridge Regression** (`alpha=1.0`).
* **Target:** Non-overlapping **21-day forward returns**.
* **Features:** 15 engineered momentum features derived from the asset universe.
* **Weight Adjustment:** The model tilts active base weights by up to **±25%**, after which the **60% single-asset cap** and **30% annualized volatility target** are re-applied.
