Portfolio Optimization using Modern Portfolio Theory

This project implements Modern Portfolio Theory (MPT) to analyze and construct optimal investment portfolios using historical stock market data. The objective is to study the trade-off between risk and return and to understand how portfolio allocation changes with different levels of risk aversion. The implementation is done in Python using real financial data obtained from Yahoo Finance.

The notebook accepts user-defined stock tickers and downloads five years of daily closing price data. The data is cleaned by forward-filling missing values, after which logarithmic returns are calculated. These returns are used to compute annualized expected returns, the covariance matrix, and the correlation matrix, assuming 252 trading days per year.

Portfolio optimization is performed using mean–variance optimization. The Efficient Frontier is constructed by minimizing portfolio variance for a range of target returns under the constraints that all portfolio weights are non-negative and sum to one. This ensures fully invested portfolios without short selling.

In addition to Efficient Frontier construction, the project studies the effect of risk aversion by solving a utility maximization problem for different values of the risk aversion parameter lambda. This allows observation of how portfolio weights shift as investor risk tolerance changes. The results are visualized using plots that show portfolio weights as a function of risk aversion.

The outputs of the project include expected annual returns, covariance and correlation matrices, Efficient Frontier data, optimized portfolio weights, and graphical visualizations. The project assumes historical returns are representative of future behavior and does not account for transaction costs, taxes, or market regime changes. Therefore, the results are intended for educational purposes only.

This project demonstrates the practical application of portfolio optimization theory and provides hands-on experience with financial data analysis and convex optimization techniques in Python.