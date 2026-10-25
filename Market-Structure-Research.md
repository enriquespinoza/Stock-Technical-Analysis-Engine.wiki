# Market Structure Research

## Research objective

Determine whether causally confirmed market structures—rather than retrospectively obvious chart shapes—provide **incremental, repeatable information** about subsequent equity behavior. A visually appealing pivot is not treated as a historical decision signal until it was confirmable with then-available data.

## TAE-002A — Causal swing highs and lows

**Status:** Implemented and merged in [PR #3](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/3).

`technical_engine.structure.confirmed_swings()` detects a swing high only if its high is strictly greater than the highs in its configured left and right windows. Swing lows are symmetrical. Equal extrema do not confirm. Parameters default to `left=2`, `right=2`, `tolerance_bps=0`.

For a candidate pivot at observation `i`, confirmation cannot occur until observation `i + right`. Each confirmed event retains:

- Swing type (`HIGH` or `LOW`) and pivot price.
- Pivot index/session and later confirmation index/session.
- Source `snapshot_id`.
- Latest source availability and retrieval timestamps across the required input prefix; `usable_at` is their maximum.

**Illustration:** A local high on Monday with `right=2` can be confirmed no earlier than the completion and availability of the second subsequent observation. Drawing a marker above Monday later is acceptable visualization; portraying it as a Monday-known entry decision is look-ahead bias.

## TAE-002B — Support and resistance level events

**Status:** Implemented and merged in [PR #4](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4), with Windows and Linux CI passed. These are validated descriptive software rules, **not** independently validated profitable trade signals.

The module derives resistance from confirmed `HIGH` swings and support from confirmed `LOW` swings. It groups same-kind prices within a configurable tolerance (default **50 basis points**) relative to an immutable first price anchor. Each additional matching confirmed swing appends a new `LevelEvent` state rather than rewriting prior states.

Records include an original anchor, average and extrema of confirmed contributing prices, swing count, creation/confirmation sessions, and conservative availability/retrieval times. An anchored cluster is a **historical price description**, not proof of an active level or profitable entry/exit location.

## Required temporal and structural tests

| Test | Reason |
|---|---|
| Prefix invariance | Later bars must not rewrite previously issued structures |
| Confirmation delay | No signal may exist before its required right-side observations |
| Equal-price/tolerance edge cases | Deterministic treatment of ties and near-equal pivots |
| Backfill timestamps | Modern downloaded data must not masquerade as historical live observations |
| Cluster identity and isolation | Support and resistance must not accidentally share identities |
| Provider and adjustment consistency | Split-adjusted data cannot be mixed silently with unadjusted data |

## Upcoming research

- **TAE-002C:** Classify observed trend and structure sequences (higher highs/lows, lower highs/lows, or mixed).
- **TAE-002D:** Descriptively label confirmed breakouts, retests and failed breakouts with explicitly defined observation times.
- **TAE-003:** Evaluate conditioned forward returns, drawdowns, and incremental information versus controls, using frozen, point-in-time samples.
- **TAE-TOS-001:** Implement independent thinkScript parity studies after Python rules are accepted.

No module described here currently authorizes brokerage execution.

**Evidence:** [Merged swing specification](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/docs/tae-002a-swings.md) · [Swing source](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/src/technical_engine/structure.py) · [Merged support/resistance PR #4](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/pull/4).
---

**Documentation status:** October 24, 2026. Source code, commits, pull requests, and CI results are authoritative. This Wiki is a research guide, not an investment recommendation.

**Navigate:** [[Home]] · [[Architecture]] · [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [[thinkorswim Integration]] · [[Development Roadmap]]
