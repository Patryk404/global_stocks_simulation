# Monte Carlo Portfolio Simulation & Risk Analysis

## Overview

How do different portfolio allocation strategies perform under uncertain market conditions?

This project uses **Monte Carlo simulation and correlated Geometric Brownian Motion (GBM)** to model stock price movements and evaluate the risk-return profiles of four portfolio allocation strategies over a one-year investment horizon.

Using historical market data from 2025, the simulation models a portfolio of ten technology and biotechnology equities, comparing how different allocation methodologies perform under two investment approaches: passive buy-and-hold and periodic monthly rebalancing.

The objective is not to predict individual stock prices, but to understand how historical returns, volatility, and cross-asset correlations influence portfolio outcomes under different allocation strategies.

## Key Results

The simulation evaluates four portfolio strategies across 100,000 buy-and-hold trials and 10,000 rebalanced trials.

| Strategy | Buy-and-Hold Mean | Sharpe Ratio | Rebalanced Mean | Sharpe Ratio |
|---|---:|---:|---:|---:|
| Equal-Weight | $133,255 | 0.76 | $130,897 | 0.72 |
| Volatility-Weighted | $132,333 | 0.81 | $130,208 | 0.78 |
| Momentum-Weighted | $146,672 | 0.94 | $145,532 | 0.95 |
| Safe Haven Mix | $133,549 | 0.88 | $132,818 | 0.87 |

**Key observations:**

- **Momentum-Weighted** achieved the highest mean portfolio value and highest Sharpe Ratio across both execution methods.
- **Volatility-Weighted** produced the lowest portfolio volatility among the buy-and-hold strategies.
- **Safe Haven Mix** provided a more defensive allocation profile through a 40% allocation to Cisco (CSCO).
- **Buy-and-Hold** consistently produced slightly higher mean portfolio values than monthly rebalancing in the simulated scenarios.

These results illustrate the trade-offs between expected returns, portfolio volatility, and allocation methodology.

## Methodology

### 1. Portfolio Construction

The simulation begins with $100,000 in hypothetical starting capital, allocated across ten publicly traded technology and biotechnology companies:

| Company | Ticker |
|---|---|
| Cisco | CSCO |
| Apple | AAPL |
| Alphabet | GOOGL |
| Microsoft | MSFT |
| NVIDIA | NVDA |
| Cloudflare | NET |
| Snowflake | SNOW |
| Uber | UBER |
| Datadog | DDOG |
| CRISPR Therapeutics | CRSP |

Historical stock prices from 2025 are used to estimate expected returns, volatility, and cross-asset covariance.

### 2. Correlated Geometric Brownian Motion

Stock prices are simulated using Geometric Brownian Motion:

dSₜ = μSₜ dt + σSₜ dWₜ

Where:

Sₜ: Stock price at time t

μ: Expected return (drift)

σ: Volatility (standard deviation of returns)

dWₜ: Brownian motion increment

dt: Time increment

To account for relationships between assets, daily shocks are drawn jointly from a multivariate normal distribution using the historical covariance matrix.

This allows the simulation to capture correlated movements rather than treating each stock as an independent asset.

The simulation uses 252 trading days per year and a daily time increment of \(1/252\).

### 3. Portfolio Allocation Strategies

Four allocation methodologies are compared:

**Equal-Weight**
- Distributes capital equally across all ten stocks.
- Provides a simple diversification benchmark.

**Volatility-Weighted**
- Allocates capital inversely to historical volatility.
- Reduces exposure to assets with larger historical price fluctuations.

**Momentum-Weighted**
- Allocates more capital to stocks with stronger historical returns.
- Emphasizes historical winners and growth potential.

**Safe Haven Mix**
- Allocates 40% of capital to Cisco (CSCO).
- Distributes the remaining 60% equally among the other nine stocks.
- Introduces a relatively lower-volatility anchor into the portfolio.

### 4. Investment Execution Methods

Each allocation strategy is tested using two approaches:

- **Buy-and-Hold:** Initial allocations remain unchanged throughout the one-year simulation.
- **Monthly Rebalancing:** Portfolio weights are reset to their target allocations every 21 trading days.

This comparison examines the impact of periodic portfolio adjustments on expected returns and volatility.

### 5. Monte Carlo Simulation

The simulation generates independent stock price trajectories and aggregates them according to each portfolio's allocation weights.

| Parameter | Configuration |
|---|---|
| Initial capital | $100,000 |
| Historical data | Calendar year 2025 |
| Simulation horizon | 252 trading days |
| Buy-and-hold trials | 100,000 |
| Rebalanced trials | 10,000 |
| Risk-free rate | 4% |
| Rebalancing frequency | Every 21 trading days |

## Risk and Performance Evaluation

The resulting portfolio distributions are evaluated using several metrics:

**Expected Portfolio Value**

The mean simulated portfolio value after one year.

**Portfolio Volatility**

The standard deviation of simulated final portfolio values, measuring dispersion in outcomes.

**95% Confidence Interval**

The report's 95% intervals summarize the range of simulated portfolio outcomes.

**Sharpe Ratio**

Measures expected excess return relative to portfolio volatility:

Sharpe Ratio = (Rₚ − Rᶠ) / σₚ

Where:

Rₚ: Expected portfolio return

Rᶠ: Risk-free rate (4%)

σₚ: Portfolio return volatility

The Sharpe Ratio provides a standardized measure for comparing the risk-adjusted performance of different allocation strategies.

## Key Findings

**1. Momentum allocation performed best in the simulated environment.**

Momentum-Weighted achieved the highest expected portfolio value in both execution approaches, reaching $146,672 under buy-and-hold and $145,532 under monthly rebalancing.

**2. Higher expected returns came with higher volatility.**

The Momentum-Weighted strategy also exhibited the highest portfolio volatility, illustrating the trade-off between growth-oriented allocations and risk exposure.

**3. Monthly rebalancing did not improve mean outcomes.**

Across all four strategies, buy-and-hold produced slightly higher expected portfolio values than monthly rebalancing.

This result is consistent with the effect of periodically selling outperforming assets and reallocating capital to underperforming ones in a bullish simulated environment.

**4. Portfolio construction materially influenced risk-adjusted performance.**

Momentum-Weighted achieved the highest Sharpe Ratios, while Volatility-Weighted and Safe Haven Mix offered comparatively lower portfolio volatility.

## Limitations and Assumptions

The simulation relies on several simplifying assumptions:

- **Historical dependence:** Expected returns and covariance are estimated from 2025 data and assumed to remain representative during the simulated period.
- **Normality:** GBM assumes normally distributed log returns and may underestimate extreme market events.
- **Frictionless trading:** Rebalancing excludes transaction costs, bid-ask spreads, slippage, and capital gains taxes.
- **Fractional shares:** The model assumes fractional shares can be purchased and traded without restrictions.
- **Market uncertainty:** Historical parameters do not guarantee future market behavior.

The simulation is an educational quantitative finance exercise, not an investment recommendation or forecast of actual market performance.

## Technologies

Python · NumPy · Pandas · Matplotlib · Seaborn · SciPy · yfinance · Monte Carlo Simulation · Stochastic Processes · Geometric Brownian Motion · Portfolio Risk Analysis

## Repository Structure

```text
Monte_Carlo_Portfolio_Simulation/
│
├── Monte_carlo_stocks.ipynb    # Simulation and analysis
├── CS166_Final-report.pdf      # Detailed methodology and findings
└── README.md                   # Project documentation
```

## Reproducibility

The project was developed in Python using Google Colab.

To reproduce the analysis:

1. Install the required Python libraries.
2. Run the notebook to retrieve historical stock data.
3. Execute the parameter estimation and covariance calculations.
4. Run the Monte Carlo simulations.
5. Compare the resulting portfolio distributions and risk-adjusted performance metrics.

Historical market data is retrieved using Yahoo Finance through the `yfinance` library.

## Disclaimer

This project is intended for educational and research purposes only. The initial capital is hypothetical, and simulated returns do not represent actual investment performance. Nothing in this project constitutes financial or investment advice.
