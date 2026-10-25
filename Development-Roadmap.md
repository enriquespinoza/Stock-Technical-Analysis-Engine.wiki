# Development Roadmap

## Project direction

The Technical Analysis Engine is being developed as a **standalone descriptive research system first**, then as an independently testable input to broader investment research. Python research validity, thinkScript equivalence, paperMoney performance, and orchestrator integration are **separate acceptance gates**.

## Status snapshot — October 24, 2026

| Milestone | Deliverable | State | Evidence |
|---|---|---|---|
| **TAE-001** | OHLCV schema, 18 baseline indicators, reproducible artifacts | Completed | [Repository code](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/tree/main/src/technical_engine) |
| **TAE-ENV-001** | Windows timezone data and symlink test compatibility | Merged | [PR #1](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/1) |
| **TAE-CI-001** | Windows + Ubuntu automated checks | Merged | [PR #2](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/2) |
| **TAE-002A** | Confirmed causal swing highs and lows | Merged; PR CI passed | [PR #3](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/3) |
| **TAE-002B** | Event-sourced support/resistance clusters | Merged; CI passed | [PR #4](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4) |
| **TAE-002C** | Trend/market-structure classification | Planned | No implementation accepted |
| **TAE-002D** | Breakout, retest and failed-breakout descriptions | Planned | No implementation accepted |
| **TAE-002E/F** | Versioned structure artifacts and final validation gate | Planned | No implementation accepted |
| **TAE-003** | Chronological conditioned forward-return evaluation | Planned | No independent performance results |
| **TAE-TOS-001** | Python/thinkScript signal-parity studies | Planned | No published parity study |
| **TAE-TOS-002** | OnDemand historical replay protocol | Planned | No completed replay |
| **TAE-TOS-003** | Forward paperMoney evaluation | Planned | No completed forward experiment |
| **ORCH integration** | Independently reviewed manifest-based research handoff | Planned | No accepted orchestrator contract |

## Work sequence and gates

### Phase A — Finish causal structure research

**Completed gate:** PR #4 passed cross-platform CI after the formatting correction and was merged. **Next task:** implement TAE-002C trend classification on a separate feature branch, with causal timing and prefix-invariance tests.

Then implement trend states and breakout/retest/failed-breakout classifications in **separate PRs**. Do not add entry orders or retrofit results into an already frozen artifact without a schema/version change.

### Phase B — Test statistical value

Predeclare hypotheses and time horizons. Build source snapshots with historically defensible data availability. Use untouched chronological holdouts, honest universe reconstruction, uncertainty estimates, overlapping-window controls, multiple-testing safeguards, and matched benchmarks. A descriptive association does not establish actionable alpha.

### Phase C — Validate in thinkorswim

Translate only compatible, stable rules to independent thinkScript studies, perform parity tests, then evaluate strategies with explicit simulation assumptions and future paperMoney observations. Do not treat plotted historical pivots as entry signals available at their historical pivot sessions.

### Phase D — Orchestrator handoff

Propose a versioned contract for inputs, model/configuration digests, output schemas, timestamps and failure modes. Validate the contract against actual orchestrator code **before** integration. The orchestrator governs handoffs; execution remains an independent downstream system with its own constraints and approvals.

## Definition of done

A milestone is completed only when it has reviewed code, documented assumptions, deterministic and edge-case tests, passing applicable CI, versioned evidence, explicit Product Owner acceptance, and no unreported limitations. A PR's presence is not evidence of a merged capability; a test pass is not evidence of profitable investment performance.

**Primary reference:** [Open pull requests](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pulls) · [CI and Actions](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/actions) · [[Validation and Findings]].
---

**Documentation status:** October 24, 2026. Source code, commits, pull requests, and CI results are authoritative. This Wiki is a research guide, not an investment recommendation.

**Navigate:** [[Home]] · [[Architecture]] · [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [[thinkorswim Integration]] · [[Development Roadmap]]
