# AIxTech Crypto Trading System v189-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class (incl. refined RSI, MACD histogram, Bollinger %B, Stochastic, ATR, ADX proxy, CCI, OBV, Williams %R, MFI proxy, Supertrend proxy, VWAP, Aroon, volume delta, Fisher Transform proxy, CMF proxy, Donchian position, ROC, Ichimoku strength proxy, multi-horizon trend 5/10/20/50, improved regime detection and anomaly dampening with z-score), advanced anomaly detection, and strengthened zero-trust cyber and data security architecture. Research and educational purposes only. Builds on v188 and prior + agent harness patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v188:

- Added Fisher Transform proxy, CMF (Chaikin Money Flow) proxy, Donchian Channel position, ROC (Rate of Change), simplified Ichimoku strength proxy
- Refined multi-horizon trend weighting and adaptive thresholds incorporating new indicators
- Enhanced anomaly dampening for extreme Fisher/ROC values
- Strengthened zero-trust security: expanded secret redaction patterns (additional chains/wallets like TON, Cardano, XRP, Stellar), improved AuditLog with more frequent key rotation stub, added basic input sanitization
- Support for expanded asset classes
- Synthetic data mode by default for CI and safe development (optional funding proxy for perps)

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
