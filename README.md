# tradernoob-lab

Paper-first research project. The aim is to test whether an AI-assisted, rules-based trading approach has a measurable edge after costs.

This is not financial advice. Nothing in this repository places live trades. Live trading is not enabled here without a gated, owner-approved change. Any live cap is tiny and set by the owner.

## Rooms

The same promotion rule applies throughout:

- **DEV** — backtests and research
- **TEST** — paper trading
- **PROD** — small, capped live money

PROD promotes the exact bytes that passed TEST.

## Execution

The language model never places or sizes live orders. Deterministic code does the fast path (data, rules, position sizing, orders, and the kill switch). The model is used only for slow, infrequent work such as reviews and post-mortems.
