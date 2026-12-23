# Robo-Advisors-Portfolio-Optimization
Robo-Advisor and Portfolio Optimization using Python. Includes client risk profiling, portfolio construction for aggressive, moderate and conservative investors, expected annual return, portfolio volatility, Sharpe ratio, and portfolio rebalancing strategies.

# Robo-Advisors & Portfolio Optimization

## Project Overview

This project focuses on Robo-Advisors and Portfolio Optimization using Python. It demonstrates how automated investment advisory systems create and manage portfolios based on different investor risk profiles.

## Dataset

Historical financial market data collected using Yahoo Finance (yfinance).

### Selected Assets
- Nifty 50 (^NSEI)
- HDFC Bank (HDFCBANK.NS)
- Gold ETF (GOLDBEES.NS)
- Debt Instrument (LIQUIDBEES.NS)
- International ETF (SPY)

## Question 2: Client Risk Profiles

Three investor profiles are created:

1. **Aggressive:** Young investor with a long investment horizon.
2. **Moderate:** Mid-career investor with balanced financial needs.
3. **Conservative:** Investor near retirement who prioritizes capital protection.

## Question 3: Portfolio Construction

Design investment portfolios for all three clients by assigning asset weights.

- Aggressive portfolio: Higher equity exposure.
- Moderate portfolio: Balanced asset allocation.
- Conservative portfolio: Higher debt and gold exposure.

All portfolio weights must total 100%.

## Question 4: Portfolio Metrics

Calculate the following metrics for each portfolio:

- Expected Annual Return
- Portfolio Volatility (Risk)
- Sharpe Ratio
- Risk-adjusted return comparison

Risk-free rate assumed: 6%.

Identify which portfolio provides the best risk-adjusted return.

## Question 5: Simple Rebalancing Logic

- Assume portfolio weights drift after six months.
- Rebalance the portfolio to its original target allocation.
- Calculate the required adjustment in asset weights.
- Explain the importance of rebalancing in Robo-Advisory systems.

## Technologies Used

- Python
- Google Colab
- Yahoo Finance (yfinance)
- Pandas
- NumPy
- Matplotlib

## Key Learning Outcomes

- Understanding investor risk profiling.
- Portfolio construction and asset allocation.
- Financial return and risk calculations.
- Sharpe ratio and portfolio performance analysis.
- Automated portfolio rebalancing.
- Understanding Robo-Advisory systems.

## Conclusion

This practical demonstrates how Robo-Advisors use investor risk profiles, financial data and portfolio optimization techniques to construct, evaluate and rebalance investment portfolios.
