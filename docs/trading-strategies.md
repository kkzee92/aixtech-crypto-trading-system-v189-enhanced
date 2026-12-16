# Trading Strategies - v189 Enhanced

## Overview
Multi-factor adaptive strategies tailored per asset class. Combines trend, momentum, volatility, volume, and regime information into a scored signal (buy/sell/hold).

## Key Indicators (implemented)
- RSI (relative strength)
- MACD histogram proxy
- Bollinger %B
- Stochastic oscillator
- ATR (Average True Range)
- ADX proxy (directional strength)
- CCI (Commodity Channel Index)
- OBV (On-Balance Volume)
- Williams %R
- MFI proxy (Money Flow Index)
- Supertrend proxy
- VWAP (Volume Weighted Average Price)
- Aroon oscillator
- Volume delta proxy (price-volume confirmation)
- Fisher Transform proxy
- CMF (Chaikin Money Flow) proxy
- Donchian Channel position
- ROC (Rate of Change)
- Ichimoku strength proxy (simplified)
- Multi-horizon trend (5/10/20/50-bar)
- Regime classification (trending / volatile_trending / high_vol / ranging)
- Anomaly z-score (returns, volume, and range)

## Regime Classification
- Based on ATR relative to price and recent return volatility + trend strength
- Influences adaptive thresholds and scoring weights

## Asset-Class Specific Weighting
Weights tuned per class:
- Higher momentum for high_vol / meme
- Higher mean-reversion for stable / yield
- Higher trend for major / perp / layer1
- Volume confirmation across classes
- ADX, multi-horizon, Supertrend, Aroon, Ichimoku for trend strength
- Fisher, ROC for momentum extremes
- Donchian, CMF for additional mean-reversion and volume confirmation

## Scoring & Signals
- Composite score with tanh-normalized contributions including new indicators
- Adaptive threshold based on regime, asset class, ADX, Supertrend, and Ichimoku alignment
- Anomaly dampening: extreme BB, RSI extremes, high ATR, high z-score, Williams extremes, extreme Fisher/ROC
- Outputs structured signal dict with component values and reason

## Risk Notes
All signals are informational only. Always validate with backtesting, paper trading, and risk management. No execution logic included.
