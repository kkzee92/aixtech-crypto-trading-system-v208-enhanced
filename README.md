# AIxTech Crypto Trading System v208-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Chande Momentum Oscillator (CMO) proxy, Relative Vigor Index (RVI) proxy, enhanced Accumulation/Distribution (A/D) line proxy, refined multi-horizon adaptive weighting), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v207 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v207:

- Added Chande Momentum Oscillator (CMO) proxy for pure momentum measurement
- Added Relative Vigor Index (RVI) proxy for vigor of price movement relative to range
- Added enhanced Accumulation/Distribution (A/D) line proxy for volume flow
- Refined multi-horizon trend confluence with further adaptive weighting
- Improved anomaly detection incorporating new indicators (CMO extremes, RVI divergences, A/D spikes)
- Strengthened zero-trust security: expanded secret redaction (more restaking/MEV/modular DA patterns), additional range spike checks in OHLC validation, refined AuditLog key rotation
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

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
