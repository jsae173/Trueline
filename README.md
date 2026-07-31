# Trueline

The from-scratch rebuild of The Signal, aimed at the market where a retail-scale
edge actually exists: **pitcher strikeout props**.

Start here:

- **[Audit: the production game model](docs/audit-production-game-model.md)** —
  what the current live model (trueline-tq.vercel.app) is, its honest
  full-season backtest results, what survived validation, and why the rebuild
  targets props instead of moneylines and totals.

The audit ends with the Strikeout Engine blueprint and the one blocking item
(The Odds API account reconciliation) before its historical backtest can run.
