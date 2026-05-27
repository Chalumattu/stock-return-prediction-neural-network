# Stock Return Prediction — Neural Network

## Overview
Predicted next-day Apple stock returns using a 
feedforward neural network built from scratch 
in PyTorch on 5 years of daily price data.

## Results
- Directional Accuracy: 53.2% 
  (above 50% random baseline)
- Identified that predicting returns rather than 
  prices is more statistically meaningful

## What I Built
- Downloaded 5 years of Apple stock data
- Engineered lag return and volatility features
- Built feedforward neural network from scratch
- Compared against zero baseline
- Measured directional accuracy

## Architecture
Input (14 features) → Linear(64) → ReLU → 
Dropout(0.2) → Linear(32) → ReLU → Linear(1)

## Key Finding
Stock prices follow close to random walk — 
predicting returns is more meaningful than 
predicting absolute prices for financial 
applications.

## Tools
Python, PyTorch, yfinance, NumPy, Pandas
