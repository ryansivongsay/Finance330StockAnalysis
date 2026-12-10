
# Stock Trend Analysis & Portfolio Performance Dashboard

## Project Description

An interactive Python financial analytics dashboard that analyzes
individual stocks and evaluates a five-stock investment portfolio
against the S&P 500 benchmark (SPY).

The application retrieves real historical market data from Yahoo
Finance and calculates financial indicators to support investment
analysis.

## Features

### Individual Stock Analysis
- Six months of historical stock data
- Current stock price
- 20-day moving average
- 50-day moving average
- Strong Uptrend / Strong Downtrend / Mixed Trend classification
- 14-day Relative Strength Index (RSI)
- Annualized 20-day volatility
- Buy, Sell, or Hold trading signal
- Interactive stock price and RSI charts
- Downloadable CSV results

### Portfolio Analysis
- Five customizable stocks
- Custom portfolio weights
- SPY benchmark comparison
- One year of historical market data
- Daily stock and portfolio returns
- Total portfolio return
- Benchmark return
- Portfolio outperformance or underperformance
- Annualized volatility
- Sharpe ratio
- Portfolio growth visualization
- Asset allocation chart
- Downloadable portfolio results

## Technologies

- Python
- Streamlit
- Yahoo Finance API (yfinance)
- Pandas
- NumPy
- Plotly

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/stock-portfolio-analytics.git
```

Navigate into the project folder:

```bash
cd stock-portfolio-analytics
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Data Source

Yahoo Finance historical market data.

## Project Purpose

This project demonstrates practical applications of Python
in financial data analytics, technical analysis, portfolio
construction, and investment performance evaluation.

## Disclaimer

This application is for educational purposes only.
Trading signals are based on simplified technical indicators
and are not guaranteed investment recommendations.
