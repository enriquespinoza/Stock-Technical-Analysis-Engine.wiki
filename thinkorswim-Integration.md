# thinkorswim Integration

## Objective and current status

The long-term objective is to use Charles Schwab's **thinkorswim Desktop** as an independent environment for chart visualization, historical strategy analysis, manual replay, and forward simulated trades. **No validated thinkScript port or paperMoney results are part of this engine today.** This page is a proposed validation design, not an installed integration.

## Important platform boundary

Python remains the authoritative implementation of TAE research rules. **thinkScript cannot import or execute the engine's Python modules directly.** Compatible indicator and structure rules will be reimplemented as independently reviewed thinkScript studies or strategies, with exact parameters and timing definitions.

```text
TAE Python source + frozen configuration
              |
              v
Dated reference signal/event ledger
              |
              v
Independent thinkScript study/strategy
              |
              v
Signal parity and timing reconciliation
              |
              v
Historical backtest / OnDemand review
              |
              v
Forward paperMoney observations
              |
              v
Archived research evidence for the orchestrator
```

## Stage 1 — Rule and signal parity

Start with baseline indicators and TAE-002A swing detections. Use identical daily bars, adjustment policy, warm-up period, calculation conventions, lookback lengths and session timezone. Compare:

- SMA-seeded EMA, Wilder RSI and ATR initialization differences.
- Prior-high/low windows that deliberately **exclude** the current bar.
- Swing marker pivot session **versus** later confirmation session.
- Tolerance and strict tie rules.
- Data availability and provider revision discrepancies.

A thinkScript chart may draw an arrow at the historical pivot **only when the display unambiguously distinguishes it from when the signal became known**. Tests must match the confirmation event, not just the final historical image.

## Stage 2 — Strategy backtests

After parity acceptance, create a separate thinkScript strategy using explicit entry conditions, exits, next-bar order timing, position size, costs and no-lookahead restrictions. Historical strategy P/L is **hypothetical**. Avoid optimizing parameters on the test period; Python independently reproduces intended entry and exit logic.

## Stage 3 — OnDemand and paperMoney

Use thinkorswim OnDemand to inspect selected historical sequences and paperMoney for a prospective, manually approved forward experiment. Archive timestamped issued signals, paper order/fill records, and discrepancies. Simulated fills do not establish real-world fill quality or live brokerage execution safety.

## Proposed repository additions (not yet implemented)

```text
thinkscript/
  studies/TAE_Market_Structure_V1.ts
  studies/TAE_Technical_Setups_V1.ts
  strategies/TAE_Setup_Backtest_V1.ts
validation/thinkorswim/
  signal_parity.py
  trade_reconciliation.py
  performance_comparison.py
```

Proposed outputs would include explicit engine/thinkScript version pairing, signal agreement and tolerance reports, differences in data histories, and a paper-trade ledger. No study or strategy is allowed to issue live orders or bypass the existing top-level orchestrator and independent execution controls.

## Acceptance gates

1. TAE market-structure Python rules have passed Windows/Linux CI and a research review.
2. Historical signal datasets are frozen and carry session, confirmation and retrieval/availability timestamps.
3. thinkScript and Python event streams pass predefined parity criteria on matched inputs.
4. Baselines and out-of-sample research results are published with appropriate limitations.
5. Paper results are evaluated separately from backtests, with no implicit deployment authority.

**See also:** [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [Research policy](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md).
---

**Documentation status:** October 24, 2026. Source code, commits, pull requests, and CI results are authoritative. This Wiki is a research guide, not an investment recommendation.

**Navigate:** [[Home]] · [[Architecture]] · [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [[thinkorswim Integration]] · [[Development Roadmap]]
