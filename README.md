# Monte Carlo Portfolio Stress Testing

## Overview
This project uses Monte Carlo simulation to model potential future portfolio outcomes, estimate downside risk, and evaluate portfolio behavior under uncertainty.

The goal is to move beyond a single historical return path and analyze a distribution of possible outcomes over a one-year investment horizon.

## Portfolio Construction

The portfolio uses a diversified ETF basket:

- SPY: U.S. large-cap equities
- QQQ: U.S. growth / technology equities
- IWM: U.S. small-cap equities
- TLT: long-duration U.S. Treasuries
- GLD: gold

Fixed portfolio weights are applied to historical daily returns to create a weighted portfolio return series.

## Methodology

### Historical Risk Metrics
Historical returns are used to estimate:

- Annualized return
- Annualized volatility
- Sharpe ratio

### Monte Carlo Simulation
The simulation generates 1,000 potential one-year portfolio paths using historical mean return and volatility assumptions.

### Terminal Value Distribution
Ending portfolio values are analyzed to estimate:

- Mean ending value
- Median ending value
- 5th percentile downside outcome
- 95th percentile upside outcome
- Probability of loss

### Drawdown Analysis
Maximum drawdowns are calculated for each simulated path to evaluate potential peak-to-trough portfolio losses.

### Stress Testing
Simple adverse market scenarios are applied to estimate portfolio impact under moderate, severe, and crisis-level selloffs.

## Charts

### Simulated Portfolio Paths
![Simulated Portfolio Paths](charts/simulated_portfolio_paths.png)

### Terminal Value Distribution
![Terminal Value Distribution](charts/terminal_value_distribution.png)

### Maximum Drawdown Distribution
![Maximum Drawdown Distribution](charts/max_drawdown_distribution.png)

## Key Insights
- Monte Carlo simulation provides a range of potential outcomes rather than relying on a single historical backtest.
- The terminal value distribution helps estimate downside risk, upside potential, and probability of loss.
- Drawdown analysis highlights the range of potential peak-to-trough losses across simulated scenarios.
- Stress testing provides a simple framework for evaluating portfolio sensitivity to adverse market shocks.

## Limitations
- Simulation assumes returns are normally distributed.
- Historical mean and volatility may not persist in the future.
- Correlations and volatility regimes are simplified.
- Transaction costs, taxes, and liquidity constraints are not included.

## Future Improvements
- Add correlated multi-asset simulations using a covariance matrix.
- Incorporate fat-tailed return distributions.
- Model changing volatility regimes.
- Add historical stress periods such as 2020 COVID selloff or 2022 rate shock.

## Technologies Used
- Python
- pandas
- NumPy
- matplotlib
- yfinance