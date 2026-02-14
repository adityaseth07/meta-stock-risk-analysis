# Meta Stock Trend and 2022 Crash Analysis (2012-2025)

## Overview
This project analyzes the historical stock performance of Meta Platforms (Facebook) from 2012 to 2025, with a focused deep-dive into the 2022 crash period.

The notebook combines trend visualization and risk metrics to evaluate:
- Long-term price behavior
- Crash severity in 2022
- Volatility changes across years
- Risk-adjusted performance using Sharpe Ratio

## Project Files
- `main.ipynb`: Full analysis workflow (data cleaning, visualization, metrics, conclusions)
- `stocks.csv`: Historical Meta stock data used in the notebook

## Analysis Workflow
1. Load and inspect stock data with `pandas`
2. Convert and set `Date` as datetime index
3. Visualize long-term closing price trend (2012-2025)
4. Isolate 2022 data and plot crash period
5. Measure crash severity:
   - Peak price in 2022
   - Lowest price in 2022
   - Percentage decline
6. Compute daily returns and compare volatility:
   - 2021 vs 2022 vs 2023
7. Compute Sharpe Ratio (risk-adjusted return):
   - 2021, 2022, 2023, and overall period

## Key Findings
- Meta showed strong long-term growth from 2012 to 2021.
- 2022 had a major drawdown.
- Crash severity in 2022:
  - Peak Price: **$338.54**
  - Lowest Price: **$88.91**
  - Decline: **73.74%**
- Volatility increased significantly in 2022 compared with 2021.
- 2023 showed signs of stabilization and recovery.

## Tech Stack
- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Open the notebook:
   ```bash
   jupyter notebook main.ipynb
   ```
3. Run all cells in order to reproduce charts and metrics.

## Notes
- Prices are in USD.
- Volume represents number of shares traded.
- Sharpe Ratio in this notebook uses a fixed risk-free rate of `0.02`.
