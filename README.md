# Quantitative Regime-Based Trading Strategy

## Overview
This project develops a quantitative framework for detecting market regimes and building adaptive trading strategies based on macroeconomic and financial market signals.

The main objective is to analyze how asset behavior changes across different economic conditions and to design dynamic allocation strategies that react to those regime shifts.

The project combines:
- Hidden Markov Models (HMMs)
- Macroeconomic indicators
- Cross-asset analysis
- Volatility measures
- Systematic trading strategies

to identify latent market regimes and improve portfolio allocation decisions.

---

## Objectives

The project aims to:

- Detect hidden market regimes using statistical learning techniques
- Analyze market behavior during different economic environments
- Compare naive and regime-aware trading strategies
- Improve risk-adjusted returns through dynamic allocation
- Reduce drawdowns during high-volatility periods

---

## Data

The analysis uses historical financial and macroeconomic data, including:

- SPY — S&P 500 ETF
- TLT — Long-term U.S. Treasury Bond ETF
- VIX — Volatility Index
- Yield curve indicators
- Momentum and trend signals
- Realized volatility measures
- Macroeconomic features

---

## Methodology

### 1. Feature Engineering

Features include:

- Lagged returns
- Moving averages
- Rolling volatility
- Momentum indicators
- Yield curve slope
- Cross-asset relative performance

---

### 2. Regime Detection

Hidden Markov Models (HMMs) are used to identify latent market regimes such as:

- Bull markets
- Bear markets
- High-volatility periods
- Crisis environments
- Transitional regimes

---

### 3. Trading Strategies

The project compares several strategies:

- Buy & Hold
- Naive allocation strategies
- SPY/TLT rotation
- Volatility-aware allocation
- Regime-based dynamic allocation

---

## Performance Metrics

Strategies are evaluated using:

- Cumulative return
- Annualized return
- Volatility
- Sharpe ratio
- Maximum drawdown
- Risk-adjusted performance

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- hmmlearn
- Matplotlib
- Seaborn
- yfinance

---

## Repository Structure

```bash
├── code_project.ipynb
├── data/
├── figures/
├── results/
└── README.md
