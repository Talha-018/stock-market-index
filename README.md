# Stock Market Prediction using LSTM

## Overview

This project predicts the next day's closing price of the S&P 500 Index using a Long Short-Term Memory (LSTM) neural network. The model combines historical stock prices, macroeconomic indicators, and technical indicators to forecast future market movements.

## Dataset

Data Sources:
- Yahoo Finance (S&P 500, VIX, US Dollar Index)
- FRED (Interest Rate, Unemployment Rate, Consumer Sentiment)

## Features

The model uses:
- Market data (Open, High, Low, Close, Volume)
- Macroeconomic indicators
- Technical indicators including RSI, MACD, ATR, EMA, SMA, Bollinger Bands, ADX, CCI, ROC, OBV, Daily Return, Log Return, and Rolling Volatility.

## Model

- LSTM (200 units)
- Dropout (0.2)
- Dense (32, ReLU)
- Adam Optimizer (Learning Rate = 0.0005)
- 60-day input sequence
- Early Stopping

## Workflow

Data Collection → Data Preprocessing → Feature Engineering → Feature Scaling → Sequence Generation → LSTM Training → Prediction → Evaluation

