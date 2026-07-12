# Regime-Based Dynamic Portfolio Allocation using Hidden Markov Models

## Overview

This project implements a dynamic portfolio allocation strategy that adapts to changing market conditions using Hidden Markov Models (HMMs). Market regimes are inferred from historical financial data and used to determine optimal portfolio allocations through convex optimization.

The complete pipeline includes data collection, feature engineering, regime detection, walk-forward validation, portfolio optimization, transaction cost modelling, and backtesting.

---

## Features

- Historical market data from Yahoo Finance
- Momentum and volatility feature engineering
- Hidden Markov Model (Gaussian HMM)
- Automatic Bull, Bear and Crisis regime identification
- Walk-forward validation to eliminate look-ahead bias
- Portfolio optimization using CVXPY
- Transaction cost modelling
- Comparison against Equal Weight and Static 60/40 benchmarks
- Performance evaluation using multiple risk-adjusted metrics

---

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- hmmlearn
- CVXPY
- SciPy
- yfinance
- scikit-learn

---

## Methodology

1. Download historical prices.
2. Generate momentum and volatility features.
3. Train a Gaussian Hidden Markov Model.
4. Identify Bull, Bear and Crisis regimes.
5. Perform walk-forward validation.
6. Optimize portfolio allocations for each regime.
7. Apply transaction costs.
8. Compare against benchmark portfolios.
9. Evaluate performance using Sharpe Ratio, Sortino Ratio, Maximum Drawdown and Calmar Ratio.

---

## Results

The dynamic strategy successfully adapts portfolio allocations based on inferred market regimes while avoiding look-ahead bias through walk-forward validation.

Performance is compared against Equal Weight and Static 60/40 benchmark portfolios using multiple risk-adjusted metrics.

---
