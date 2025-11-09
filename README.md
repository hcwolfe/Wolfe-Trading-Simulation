This project builds and tests a machine learning–based trading strategy using historical stock data.
A Random Forest model is trained on features such as moving averages, momentum, and volatility to predict next-day price movement. The strategy then selects the stock with the highest predicted return and either buys, sells, or holds based on the model’s signal.

The strategy was backtested using real market data, starting with $100,000:

2008 bear market backtest: Strategy preserved capital and avoided major drawdowns.

2024 market backtest: The strategy returned ~100% more than simply holding the S&P 500 / uniform index ETF over the same period.

This demonstrates that the model can adapt to changing market conditions and potentially outperform passive investing when properly trained and evaluated — though results are not guaranteed in live trading.