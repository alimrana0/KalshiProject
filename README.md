# Kalshi Prediction Market Research

A quantitative research project exploring the relationship between macroeconomic news and prediction market pricing using Kalshi CPI markets.

## Overview

This project builds a historical dataset of Kalshi Consumer Price Index (CPI) prediction markets by combining market data with financial news. The goal is to create a research-ready dataset for studying how macroeconomic information is incorporated into prediction market prices and to support future forecasting and trading models.

## Features

- Downloads historical Kalshi market snapshots from the public S3 archive
- Reconstructs CPI prediction market probabilities across strikes and expirations
- Collects macroeconomic news from multiple financial RSS feeds
- Generates semantic embeddings using FinBERT
- Aligns news features with market data to create a unified time-series dataset
- Parses finalized contracts to recover realized CPI outcomes

## Technologies

- Python
- Pandas
- Requests
- BeautifulSoup
- HuggingFace Transformers (FinBERT)
- NumPy
- Kalshi Public API
- RSS News Feeds

## Pipeline

1. Download historical Kalshi market data
2. Parse and clean CPI prediction markets
3. Collect and preprocess macroeconomic news
4. Generate FinBERT embeddings for each article
5. Merge market and news datasets by timestamp
6. Produce research-ready datasets for quantitative analysis

## Future Work

- Train predictive models using market and NLP features
- Identify pricing inefficiencies in prediction markets
- Develop trading signals based on macroeconomic news
- Backtest systematic prediction market strategies

## Disclaimer

This project is intended for quantitative research and educational purposes only and does not constitute financial advice.
