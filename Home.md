# Stock Technical Analysis Engine

**A modular, reproducible technical-analysis research framework for systematic equity evaluation.**

## Project Overview

The **Stock Technical Analysis Engine (TAE)** is an independent, Python-based research engine for validating daily OHLCV market data, calculating deterministic technical indicators, identifying causal market structure, and ultimately evaluating whether technical features improve the broader investment research process.

The engine is **research-only**. It does not place trades, access brokerage execution credentials, authorize portfolio allocations, or replace the **Systematic Trading Research Platform** as top-level investment research orchestrator.

## Research Architecture

```text
Market Data / Provider Snapshot
             |
             v
OHLCV Validation and Normalization
             |
             v
Deterministic Technical Indicators
             |
             v
Confirmed Swing-Point Detection
             |
             v
Support / Resistance Research
             |
             v
Future Trend and Setup Research
             |
             v
Future Outcome Validation
             |
             v
Versioned Research Artifacts
             |
             v
Top-Level Research Orchestrator
```

**Boundary:** Not all boxes above are implemented. The existing technical indicator artifact pipeline is operational; causal swings and support/resistance currently exist as research modules. Further artifact integration and orchestrator handoffs require separate, versioned acceptance tests.

## Development Status

*Verified GitHub snapshot: October 24, 2026.*

| Milestone | Scope | Status |
| --- | --- | --- |
| TAE-001 | Foundation, validated OHLCV, indicators, immutable artifacts | Completed |
| TAE-ENV-001 | Windows support and timezone dependency | Merged |
| TAE-CI-001 | Automated Python, Ruff and build checks on Windows/Linux | Merged |
| TAE-002A | Confirmed swing highs/lows with delayed confirmation | Merged |
| TAE-002B | Causal support/resistance event clustering | Merged (PR #4) |
| TAE-002C | Trend classification | Planned |
| TAE-002D | Breakout, retest and failed-breakout classifications | Planned |
| TAE-003 | Out-of-sample forward-return research | Planned |
| TAE-TOS-001 | Independent thinkorswim / thinkScript parity validation | Planned |

**Software correctness does not imply trading profitability.** Predictive claims require new point-in-time experiments and out-of-sample evidence.

## Implemented Research Capabilities

### Technical indicators

TAE-001 provides deterministic moving averages, momentum and volatility measures, volume context, and trailing price extremes. The engine records calculation conventions, warm-up periods, source provenance and artifact hashes.

### Causal swing points

TAE-002A separates each **pivot session** from its later **confirmation session**. Confirmation requires a configurable number of succeeding observations. Historical pivots must not be represented as actionable signals before the required data was available and retrieved.

### Support and resistance

TAE-002B groups *confirmed* swing points into descriptive price-level event histories, preserving prior cluster states rather than rewriting them. These levels are not yet independently validated trading signals, and their persistence or predictive value is not assumed.

## Research Validation Principles

1. Validate market-data provenance, adjustment policy, session ordering and knowledge timestamps.
2. Verify deterministic outputs, reproducibility, and absence of future-data leakage.
3. Separate descriptive market structure from claims about forecast performance.
4. Predefine evaluation horizons, controls, costs, and out-of-sample boundaries before performance studies.
5. Preserve immutable original observations and historical research outputs.
6. Require reviewed pull requests and cross-platform validation before accepting new modules.

## Planned thinkorswim Evaluation

A later milestone will implement independently verified **thinkScript studies** to compare supported technical rules against Python outputs. Research can then expand to historical Strategy Reports, OnDemand replay and paperMoney simulations. thinkorswim does not directly execute the Python engine, and no thinkScript strategy is claimed to be validated today.

## Wiki Navigation

- [Architecture](Architecture)
- [Technical Indicators](Technical-Indicators)
- [Market Structure Research](Market-Structure-Research)
- [Validation and Findings](Validation-and-Findings)
- [thinkorswim Integration](thinkorswim-Integration)
- [Development Roadmap](Development-Roadmap)

These links become navigable after the corresponding Wiki pages have been published.

## Source of Truth

- [GitHub repository](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine)
- [Architecture in source control](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/architecture.md)
- [Research policy](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md)
- [Causal swing specification](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/tae-002a-swings.md)
- [TAE-002B merged pull request](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4)
- [GitHub Actions](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/actions)

**Project principle:** Technical analysis must demonstrate reproducible, incremental research value before it influences wider portfolio decision-making. Source code, approved pull requests and versioned research artifacts are authoritative; this Wiki is supporting documentation.
