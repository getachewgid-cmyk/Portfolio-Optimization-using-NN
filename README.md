Network-Based Portfolio Optimization Using S&P 500
Overview

This project applies network analysis and graph theory to portfolio optimization using historical S&P 500 stock data. Instead of relying solely on traditional portfolio optimization techniques, the project models the stock market as a network where nodes represent stocks and edges represent correlations between their returns. Multiple network centrality measures are used to identify influential (central) and less connected (peripheral) stocks, and their portfolio performance is compared with the S&P 500 benchmark.

Objectives
Collect historical price data for all S&P 500 constituents (2011–2020)
Calculate daily logarithmic returns
Generate the correlation matrix
Transform correlations into a financial network
Compute network topology metrics:
Degree Centrality
Betweenness Centrality
Degree Distance Criterion
Correlation Distance Criterion
Distance-Based Criterion
Select the top central and peripheral stocks
Construct portfolios based on network characteristics
Compare portfolio performance against the S&P 500 benchmark
Technologies
Python
Pandas
NumPy
NetworkX
Matplotlib
Plotly
Jupyter Notebook
Project Structure
portfolio-optimization/
│── data/
│── notebooks/
│── src/
│── images/
│── README.md
│── requirements.txt
Results

The analysis demonstrates how network topology can be used to identify stocks with different structural roles in the market. Central and peripheral portfolios are evaluated against the S&P 500 benchmark to analyze differences in return, diversification, and overall performance.

Skills Demonstrated
Quantitative Finance
Portfolio Optimization
Financial Network Analysis
Graph Theory
Python Programming
Data Analysis
Data Visualization
Performance Backtesting
Future Improvements
Dynamic portfolio rebalancing
Minimum Spanning Tree optimization
Machine Learning for return prediction
Risk-adjusted portfolio optimization
Streamlit interactive dashboard
Author

Getachew Giday

MBA | CPA | Data Scientist | AI & Quantitative Finance Enthusiast
