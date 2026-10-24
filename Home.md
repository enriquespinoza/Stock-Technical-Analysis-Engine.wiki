<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Stock Technical Analysis Engine</span></h1><p><strong><span>A modular, reproducible technical-analysis research framework for systematic equity evaluation.</span></strong></p><h2><span>Project Overview</span></h2><p><span>The Stock Technical Analysis Engine (TAE) is an independent Python-based research system designed to examine historical and evolving stock-price behavior using technical indicators, market structure, and statistically evaluated setups.</span></p><p><span>The engine's primary objective is to determine whether technical-analysis features provide measurable additional information when evaluating stocks identified by the broader investment research platform.</span></p><p><span>The project emphasizes:</span></p><ul><li><p><span>Reproducible technical indicator calculations.</span></p></li><li><p><span>Point-in-time data validation and historical integrity.</span></p></li><li><p><span>Causal market-structure detection without look-ahead bias.</span></p></li><li><p><span>Independent testing of technical setups.</span></p></li><li><p><span>Version-controlled research findings and immutable artifacts.</span></p></li><li><p><span>Cross-platform validation using automated tests.</span></p></li><li><p><span>Future independent comparison against thinkorswim's thinkScript environment.</span></p></li></ul><p><strong><span>Research-only:</span></strong><span> The Technical Analysis Engine does not place trades, control brokerage accounts, or independently authorize portfolio allocations.</span></p><div><hr></div><h2><span>System Architecture</span></h2><p><span>The engine is developed as an independent research component within the broader Systematic Trading Research Platform.</span></p><pre><code><span>Stock Market Data
       |
       v
Data Validation and Normalization
       |
       v
Technical Indicator Calculation
       |
       v
Market Structure Analysis
       |
       v
Technical Setup Classification
       |
       v
Historical Outcome Evaluation
       |
       v
Versioned Research Artifacts
       |
       v
Top-Level Research Orchestrator</span></code></pre><p><span>The orchestrator retains responsibility for coordinating outputs from independent research engines. No individual engine replaces the orchestrator or assumes execution authority.</span></p><h2><span>Development Status</span></h2><p><em><span>Snapshot: October 24, 2026</span></em></p>
Milestone | Description | Status
-- | -- | --
TAE-001 | Foundation, OHLCV validation, technical indicators, and immutable artifacts | Complete
TAE-ENV-001 | Windows compatibility and timezone dependency support | Merged
TAE-CI-001 | Automated Windows and Linux testing | Merged
TAE-002A | Causal swing-high and swing-low detection | Merged
TAE-002B | Support and resistance clustering | Draft PR; validation unresolved
TAE-002C | Trend classification | Planned
TAE-002D | Breakout, retest, and failed-breakout research | Planned
TAE-003 | Historical forward-return evaluation | Planned
TAE-TOS-001 | thinkorswim study and strategy compatibility | Planned

<p><span>thinkScript will reproduce compatible analytical rules rather than execute Python code directly.</span></p><p><span>No thinkorswim integration should be presented as validated until signal-parity testing has been completed.</span></p><h2><span>Data Provenance and Research Artifacts</span></h2><p><span>The project preserves input-source information, configuration details, feature metadata, validation findings, and cryptographic hashes of research artifacts.</span></p><p><span>Reproducible runs are designed to avoid silently overwriting existing research evidence.</span></p><p><span>Generated research artifacts are kept separate from repository source code. Sensitive credentials, proprietary market data, and personal brokerage information must not be committed to the public repository.</span></p><h2><span>Development Standards</span></h2><ul><li><p><span>Python 3.11.</span></p></li><li><p><span>Locked dependency management using </span><code><span>uv</span></code><span>.</span></p></li><li><p><span>Automated testing with </span><code><span>pytest</span></code><span>.</span></p></li><li><p><span>Static linting and formatting with Ruff.</span></p></li><li><p><span>GitHub Actions validation across Windows and Linux.</span></p></li><li><p><span>Feature branches and pull-request reviews.</span></p></li><li><p><span>Independent, versioned research modules.</span></p></li><li><p><span>Explicit documentation of limitations and unvalidated findings.</span></p></li></ul><h2><span>Future Research Questions</span></h2><p><span>The Technical Analysis Engine will investigate:</span></p><ol start="1"><li><p><span>Do confirmed market-structure patterns provide information about subsequent stock returns?</span></p></li><li><p><span>Which technical conditions are associated with favorable or unfavorable risk characteristics?</span></p></li><li><p><span>Does technical confirmation improve the quality of Stock Scanner Engine selections?</span></p></li><li><p><span>Are these relationships stable across market regimes?</span></p></li><li><p><span>Can independently implemented thinkScript studies reproduce Python classifications?</span></p></li><li><p><span>Do results remain consistent in unseen data and forward paper simulations?</span></p></li></ol><h2><span>Repository and Research Links</span></h2><ul><li><p><a href="https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine"><span>Technical Analysis Engine — GitHub Repository</span></a></p></li><li><p><a href="https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/architecture.md"><span>Foundation and Architecture</span></a></p></li><li><p><a href="https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md"><span>Research Policy</span></a></p></li><li><p><a href="https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/tae-002a-swings.md"><span>TAE-002A Swing Detection</span></a></p></li><li><p><a href="https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4"><span>TAE-002B Support and Resistance — Draft PR #4</span></a></p></li><li><p><a href="https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/actions"><span>Automated Validation</span></a></p></li></ul><div><hr></div><p><strong><span>Project principle:</span></strong><span> Technical analysis must demonstrate reproducible, incremental research value before it can influence broader portfolio decision-making.</span></p><p><span>The source code, versioned artifacts, pull requests, and validation reports remain the authoritative evidence for implementation status.</span></p></body></html><!--EndFragment-->
</body>
</html># Stock Technical Analysis Engine

**A modular, reproducible technical-analysis research framework for systematic equity evaluation.**

## Project Overview

The Stock Technical Analysis Engine (TAE) is an independent Python-based research system designed to examine historical and evolving stock-price behavior using technical indicators, market structure, and statistically evaluated setups.

The engine's primary objective is to determine whether technical-analysis features provide measurable additional information when evaluating stocks identified by the broader investment research platform.

The project emphasizes:

- Reproducible technical indicator calculations.
- Point-in-time data validation and historical integrity.
- Causal market-structure detection without look-ahead bias.
- Independent testing of technical setups.
- Version-controlled research findings and immutable artifacts.
- Cross-platform validation using automated tests.
- Future independent comparison against thinkorswim's thinkScript environment.

**Research-only:** The Technical Analysis Engine does not place trades, control brokerage accounts, or independently authorize portfolio allocations.

---

## System Architecture

The engine is developed as an independent research component within the broader Systematic Trading Research Platform.

```text
Stock Market Data
       |
       v
Data Validation and Normalization
       |
       v
Technical Indicator Calculation
       |
       v
Market Structure Analysis
       |
       v
Technical Setup Classification
       |
       v
Historical Outcome Evaluation
       |
       v
Versioned Research Artifacts
       |
       v
Top-Level Research Orchestrator
```

The orchestrator retains responsibility for coordinating outputs from independent research engines. No individual engine replaces the orchestrator or assumes execution authority.

## Development Status

*Snapshot: October 24, 2026*

| Milestone | Description | Status |
|---|---|---|
| TAE-001 | Foundation, OHLCV validation, technical indicators, and immutable artifacts | Complete |
| TAE-ENV-001 | Windows compatibility and timezone dependency support | Merged |
| TAE-CI-001 | Automated Windows and Linux testing | Merged |
| TAE-002A | Causal swing-high and swing-low detection | Merged |
| TAE-002B | Support and resistance clustering | Draft PR; validation unresolved |
| TAE-002C | Trend classification | Planned |
| TAE-002D | Breakout, retest, and failed-breakout research | Planned |
| TAE-003 | Historical forward-return evaluation | Planned |
| TAE-TOS-001 | thinkorswim study and strategy compatibility | Planned |

**Important:** Planned capabilities and unmerged experiments are not validated project results.

## Research Capabilities

### 1. Technical Indicators

The foundation calculates deterministic technical features from normalized OHLCV data. Feature definitions, parameters, and warm-up conventions are recorded for reproducibility.

Research areas include price trends, momentum, volatility, volume participation, and historical price extremes.

### 2. Causal Swing-Point Detection

TAE-002A identifies confirmed swing highs and lows using configurable preceding and succeeding observations.

It distinguishes between:

- **Pivot session:** The historical session containing the local high or low.
- **Confirmation session:** The later session when sufficient evidence exists to confirm the pivot.
- **Usable timestamp:** The conservative point when the required source data has become available and retrieved.

This distinction prevents future information from being presented as if it were known at the historical pivot.

### 3. Support and Resistance Research

TAE-002B is developing price-level clusters derived from confirmed swing points.

The proposed implementation groups similar price levels, maintains immutable event histories, and distinguishes support from resistance.

This module is still undergoing validation. Its detected levels are descriptive historical observations, not proven predictive signals.

### 4. Technical Setup Evaluation

Future development will evaluate trend classifications, breakouts, retests, and failed breakouts.

Research will examine whether these conditions are associated with differences in subsequent returns, downside risk, and broader market-regime behavior.

---

## Research Validation Methodology

The engine follows a staged validation approach.

**Stage 1 — Software correctness**

Verify deterministic calculations, valid input handling, exact output reproduction, and automated test coverage.

**Stage 2 — Historical causality**

Confirm that each historical feature or classification uses only information available at the relevant observation time.

**Stage 3 — Descriptive outcome research**

Measure subsequent price behavior after identified setups across predefined horizons and independent historical samples.

**Stage 4 — Independent platform comparison**

Translate supported rules into thinkScript and compare their outputs with Python research results.

**Stage 5 — Forward paper evaluation**

Observe newly generated classifications and evaluate predefined hypothetical strategies using thinkorswim paperMoney, without allowing observed outcomes to rewrite earlier predictions.

Backtest profitability, predictive effectiveness, and execution reliability are separate research questions.

## thinkorswim Integration Roadmap

The project will eventually support independent evaluation through Charles Schwab's thinkorswim environment.

Planned components:

| Component | Intended purpose |
|---|---|
| thinkScript Studies | Chart technical structures and confirmed setups |
| thinkScript Strategies | Evaluate hypothetical historical entries and exits |
| OnDemand | Replay historical market periods |
| paperMoney | Conduct forward simulated trading experiments |
| Python Reconciliation | Compare signals, timestamps, and simulated outcomes |

thinkScript will reproduce compatible analytical rules rather than execute Python code directly.

No thinkorswim integration should be presented as validated until signal-parity testing has been completed.

## Data Provenance and Research Artifacts

The project preserves input-source information, configuration details, feature metadata, validation findings, and cryptographic hashes of research artifacts.

Reproducible runs are designed to avoid silently overwriting existing research evidence.

Generated research artifacts are kept separate from repository source code. Sensitive credentials, proprietary market data, and personal brokerage information must not be committed to the public repository.

## Development Standards

- Python 3.11.
- Locked dependency management using `uv`.
- Automated testing with `pytest`.
- Static linting and formatting with Ruff.
- GitHub Actions validation across Windows and Linux.
- Feature branches and pull-request reviews.
- Independent, versioned research modules.
- Explicit documentation of limitations and unvalidated findings.

## Future Research Questions

The Technical Analysis Engine will investigate:

1. Do confirmed market-structure patterns provide information about subsequent stock returns?
2. Which technical conditions are associated with favorable or unfavorable risk characteristics?
3. Does technical confirmation improve the quality of Stock Scanner Engine selections?
4. Are these relationships stable across market regimes?
5. Can independently implemented thinkScript studies reproduce Python classifications?
6. Do results remain consistent in unseen data and forward paper simulations?

## Repository and Research Links

- [[Technical Analysis Engine — GitHub Repository](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine)](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine)
- [[Foundation and Architecture](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/architecture.md)](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/architecture.md)
- [[Research Policy](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md)](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md)
- [[TAE-002A Swing Detection](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/tae-002a-swings.md)](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/tae-002a-swings.md)
- [[TAE-002B Support and Resistance — Draft PR #4](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4)](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4)
- [[Automated Validation](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/actions)](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/actions)

---

**Project principle:** Technical analysis must demonstrate reproducible, incremental research value before it can influence broader portfolio decision-making.

The source code, versioned artifacts, pull requests, and validation reports remain the authoritative evidence for implementation status.