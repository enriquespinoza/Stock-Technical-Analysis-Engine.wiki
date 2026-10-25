# Validation and Findings

## What has been demonstrated

The evidence published to date validates **software behavior and reproducibility**, not predictive skill, investment profitability, or live execution safety.

| Area | Verified observation | Limit |
|---|---|---|
| TAE-001 foundation | Deterministic OHLCV validation, feature calculations, artifact integrity tests | Synthetic correctness is not real-market profitability |
| Windows development | Local tests reported **210 passed, 1 skipped** after environment fixes | Windows symlink-creation test skipped due to OS privilege restriction |
| CI infrastructure | [PR #2](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/2) merged; Windows/Ubuntu validation in GitHub Actions | CI does not replace independent research evaluation |
| TAE-002A swings | Local tests reported **217 passed, 1 skipped**; [PR #3](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/3) cross-platform workflow completed successfully and merged | Only deterministic/descriptive signal correctness established |
| TAE-002B levels | [PR #4](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4) merged; corrected implementation passed Windows and Ubuntu CI | Descriptive clustering correctness does not establish forecast effectiveness |
| Financial results | **No measured trading edge published** | No validated out-of-sample P/L or live trading results |

**Evidence cutoff:** October 24, 2026. Recheck links before claiming current status. Passing static analysis or unit tests should never be presented as statistical proof of effectiveness.

## Evidence hierarchy

1. **Code contract:** Does the implementation match the documented formula and timing rule?
2. **Determinism and causality:** Do identical input snapshots reproduce identical outputs, and do later bars leave prior decisions unchanged?
3. **Data integrity:** Are sessions, provider origin, adjustment policy, corporate actions and retrieval/availability timestamps defensible?
4. **Independent historical evaluation:** Does the rule improve outcomes on genuinely unseen periods compared with baselines?
5. **thinkorswim parity:** Does independently written thinkScript match the Python signal at the same *confirmation* time?
6. **Forward simulation:** Do out-of-sample paperMoney results resemble predeclared expectations after costs, sizing and simulated fills?

Each gate addresses a different source of error. None authorizes real-money execution by itself.

## Proposed evaluation design (not yet performed)

For each frozen source snapshot and model/configuration version, issue a state ledger with the original decision timestamp. Evaluate predefined horizons (for example 1, 3, 5, 10 and 20 sessions) after observations mature. Report positive-return frequency, conditional mean/median, volatility, maximum adverse/favorable excursion, turnover, and uncertainty ranges.

Compare setups with meaningful controls: unconditional matched-universe returns, simple momentum rules, existing scanner outputs, and matched non-setup stocks. Condition on market regimes only after the split and hypothesis policy is fixed. Address overlapping horizons, repeated signals per ticker, survivorship, corporate actions, transaction costs, and multiple testing. Maintain chronological development, validation and final test sets.

A favorable conditional return observed after selecting a pattern is not by itself a tradable causal advantage. In particular, the source's actual *retrieval* time must not be replaced with the historical session date when constructing decision opportunities.

## Current limitations and next acceptance actions

- Preserve merged PR #4 test and CI evidence; expand causal level edge-case testing as future integrations are proposed.
- Introduce explicit versioned artifacts for market-structure event outputs instead of silently altering TAE-001 frozen features.
- Perform independent thinkScript parity testing; no such study is certified today.
- Design genuine point-in-time multi-ticker historical and forward experiments before making predictive claims.
- Preserve failed or unverified tests as visible findings rather than hiding them.

**Sources:** [CI workflow](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/.github/workflows/ci.yml) · [PR #3 validation](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/actions/runs/40117332833) · [Merged PR #4](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4) · [Research policy](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/research-policy.md).
---

**Documentation status:** October 24, 2026. Source code, commits, pull requests, and CI results are authoritative. This Wiki is a research guide, not an investment recommendation.

**Navigate:** [[Home]] · [[Architecture]] · [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [[thinkorswim Integration]] · [[Development Roadmap]]
