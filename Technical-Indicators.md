# Technical Indicators

## Implemented deterministic features (TAE-001)

The baseline engine calculates **18 technical output columns** from normalized daily OHLCV data. These are descriptive measurements, **not** validated predictors or trading recommendations. All formulas follow the exact source configuration, not generic assumptions about similarly named platform indicators.

| Feature family | Current defaults | Calculation convention |
|---|---|---|
| Simple moving average | SMA 20, 50, 200 | Arithmetic mean of trailing closes, including current bar |
| Exponential moving average | EMA 9, 21, 50 | SMA seed; smoothing factor `2 / (n + 1)` |
| Relative Strength Index | RSI 14 | Wilder average gains/losses; flat case 50, gain-only 100, loss-only 0 |
| MACD | 12, 26, 9 | SMA-seeded EMAs; MACD line, signal line, histogram |
| Average True Range | ATR 14 | Wilder smoothing; first true range is high minus low |
| Realized volatility | 20 log returns | Sample standard deviation (`ddof=1`) × `sqrt(252)` by default |
| Rate of change | ROC 5, 10, 20 | `100 × (close_t / close_(t-n) − 1)` |
| Relative volume | 20 prior sessions | Current volume / mean of **strictly previous** 20 volumes |
| Prior price extrema | Prior high / low 20 | Highest high / lowest low of **strictly previous** 20 sessions |

Count: 3 SMA + 3 EMA + 1 RSI + 3 MACD + 1 ATR + 1 volatility + 3 ROC + 1 relative volume + 2 prior extrema = **18**.

## Timing and warm-up rules

- Current close, volume, high, and low are not considered usable before the relevant observation is available.
- Prior-high/prior-low baselines exclude the current session; the indicator row itself may still depend on the current session's inputs.
- If a window lacks enough data, the corresponding Python value is `None`; CSV exports use an empty field rather than fabricating history.
- A missing relative-volume denominator (zero baseline) yields an undefined result.
- `feature_available_at` conservatively covers input availability across the used prefix; it does not by itself demonstrate historical execution feasibility.
- No rounding of analytical values is applied in the model; numerical results use Python binary64 floats.

## Configuring the features

The authoritative defaults are in [`config/default.json`](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/config/default.json), implemented by the frozen `IndicatorConfig` model. Changes to formula conventions or parameter sets require explicit versioning and new immutable research runs.

For local validation:

```bash
uv sync --locked --all-extras
uv run --locked pytest -q tests/test_indicators.py
uv run --locked ruff check .
```

A test passing only means the code follows its stated contract; it does not mean an indicator predicts market returns.

## Research questions to be evaluated

1. Are the indicators reproducible across Python and independently authored thinkScript equivalents?
2. Which indicators add information beyond simple price momentum and the stock scanner's existing factors?
3. Do apparent relationships survive chronological holdouts, provider revisions, and market-regime changes?
4. What is the error introduced by differing EMA/RSI/ATR initialization conventions across charting platforms?

**Evidence:** [Indicator source](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/src/technical_engine/indicators.py) · [Default configuration](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/config/default.json) · [Technical indicator tests](https://github.com/enriquespinoza/Stock-Technical-Analysis-Engine/blob/main/tests/test_indicators.py).
---

**Documentation status:** October 24, 2026. Source code, commits, pull requests, and CI results are authoritative. This Wiki is a research guide, not an investment recommendation.

**Navigate:** [[Home]] · [[Architecture]] · [[Technical Indicators]] · [[Market Structure Research]] · [[Validation and Findings]] · [[thinkorswim Integration]] · [[Development Roadmap]]
