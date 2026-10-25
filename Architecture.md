# Architecture

## Purpose and boundaries

The **Stock Technical Analysis Engine (TAE)** is a standalone Python 3.11 research producer. It validates daily OHLCV snapshots, computes deterministic technical indicators, and preserves reproducible research artifacts. The separate [Systematic Trading Research Platform](https://github.com/enriquespinoza/Systematic-Trading-Research-Platform) is the intended top-level orchestrator. **TAE does not place orders, allocate capital, operate a brokerage connection, or grant execution authority.** No tested orchestrator handoff exists yet.

## Data flow

```text
External source / already-retrieved Schwab price history
                 |
                 v
        Provider normalization
                 |
                 v
       Immutable OHLCVDataset
                 |
                 v
  Validation (schema, price, time, provenance)
            /                \
           v                  v
  Indicator features     Market structure
    (TAE-001)          (TAE-002A in main)
           |                  |
           v                  v
  Versioned artifact     Standalone research
  writer (TAE-001)       objects; artifact
                          contract pending
                 |
                 v
    Proposed manifest-based orchestrator review
                 (not integrated)
```

The Schwab normalizer accepts an **already retrieved** daily-candle response. It does not authenticate, download prices, repair bad observations, or silently infer corporate actions. See [`providers/schwab.py`](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/src/technical_engine/providers/schwab.py).

## Data contract

`OHLCVDataset` represents one symbol, provider, adjustment policy, and captured snapshot. Each immutable `OHLCVBar` records its session, OHLCV values, provider, `snapshot_id`, timezone-aware `available_at` and `retrieved_at`, adjustment policy, quality flag, and optional corporate-action metadata.

Validation rejects nonfinite or nonpositive prices, invalid OHLC relationships, negative volume, duplicate/out-of-order sessions, inconsistent provenance, and invalid timestamps. Zero volume and suspect data produce warnings. An exchange calendar must be supplied when complete session coverage matters. Source data is not automatically sorted, filled, split-adjusted, or imputed.

A session date is **not** an availability timestamp. Today's downloaded adjusted history cannot be presumed to have existed in that form years ago.

## Indicator and structure computation

`src/technical_engine/indicators.py` contains deterministic, trailing indicator calculations with explicit warm-up semantics and configured formula conventions. `src/technical_engine/structure.py` contains causal confirmed swings: the pivot is not known until sufficient right-hand observations exist, and historical retrieval/availability times are retained.

TAE-002B support/resistance level events have merged into `main` following cross-platform CI validation. Neither swing objects nor level events have been added to the frozen TAE-001 artifact output contract.

## Published research artifacts

The TAE-001 CLI accepts a normalized JSON input, versioned indicator configuration, output root, and timezone-aware run timestamp. An accepted run creates a content-derived `run-<sha256>/` directory with:

| Artifact | Role |
|---|---|
| `input_snapshot.json` | Canonical normalized OHLCV source and provenance |
| `features.csv` | Indicator values and row-level timestamps |
| `feature_metadata.json` | Formula, units, warm-up, and feature conventions |
| `data_quality.json` | Validation findings |
| `manifest.json` | Input/output hashes, configuration, engine version, run timestamp |

An identical rerun checks existing bytes. A modified or incomplete run causes failure rather than silent overwrite. Atomic rename protects publication against cooperative concurrent writers; it is **not** a substitute for durable, access-controlled or digitally signed archives.

## Repository and governance boundaries

- Source changes use feature branches and human-reviewed PRs.
- Tests run in GitHub Actions on Windows and Ubuntu with Python 3.11, `uv`, pytest, Ruff and package build.
- `data/` and `reports/` hold local source snapshots and generated research histories; do not commit credentials, personal account records or licensed data.
- Changes to the orchestrator, scanner, optimizer, TMF prediction versions or execution engine require separate scope and approval.
- The proposed orchestrator input contract requires independent schema/version/lineage validation before integration.

**Source evidence:** [Architecture specification](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/architecture.md) · [Research policy](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md) · [Artifact writer](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/src/technical_engine/artifacts.py).
---

**Documentation status:** October 24, 2026. Source code, commits, pull requests, and CI results are authoritative. This Wiki is a research guide, not an investment recommendation.

**Navigate:** [[Home]] · [[Architecture]] · [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [[thinkorswim Integration]] · [[Development Roadmap]]
