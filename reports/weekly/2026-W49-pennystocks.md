# Weekly Report — `pennystocks` — 2026-W49

Generated: 2026-11-30  ·  Source: `apewisdom:pennystocks`  ·  Lookback: 7 days

[← Back to dashboard](2026-W49.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **9 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| VIVK | — | — | — | — | — | — | — | — | _insufficient_data_ |
| IVVD | +200.29% | +0.263 | -0.017 | -0.437 | -3.238 | -0.054 | 0.027 | 332 | Weak profitability; Low explanatory power — likely sentiment-driven |
| MSS | -86.06% | -0.036 | +0.647 | -1.610 | -1.006 | +0.999 | 0.059 | 332 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| AKAN | -225.54% | +0.038 | -0.017 | -0.764 | -2.213 | +1.794 | 0.059 | 332 | Growth tilt; Weak profitability; Conservative investment; Significant negative alpha; Modest factor fit |
| AAPL | +3.31% | +1.404 | -0.086 | +0.070 | +0.790 | +0.081 | 0.570 | 332 | Robust profitability |
| BYND | -17.34% | +0.960 | +0.790 | +0.017 | -1.327 | +2.181 | 0.027 | 332 | Small-cap tilt; Weak profitability; Conservative investment; Low explanatory power — likely sentiment-driven |
| AVGO | +68.99% | +1.544 | -0.110 | -1.488 | +0.069 | -0.111 | 0.463 | 332 | Growth tilt |
| IT | -81.44% | +0.815 | +0.404 | -0.232 | +0.202 | +0.085 | 0.131 | 332 | Significant negative alpha; Modest factor fit |
| IQ | -33.12% | +1.133 | +0.324 | +0.197 | -0.502 | +0.017 | 0.179 | 332 | Weak profitability; Modest factor fit |
| INTC | +26.14% | +1.553 | -0.400 | +1.548 | -1.886 | +0.234 | 0.291 | 332 | Value tilt; Weak profitability |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| MSS | **85.19** | 33.33 | 22.22 | 29.63 | 0.031 | +0.106 | 1.9885 | 0.0689 | 83 |
| BYND | **66.67** | 29.63 | 11.11 | 25.93 | 0.132 | -0.652 | 1.8648 | 0.0646 | 83 |
| AKAN | **66.67** | 25.93 | 7.41 | 33.33 | 0.169 | -1.408 | 2.6498 | 0.0918 | 83 |
| INTC | **66.67** | 14.81 | 33.33 | 18.52 | 0.361 | +0.966 | 1.0405 | 0.0361 | 83 |
| IVVD | **59.26** | 18.52 | 18.52 | 22.22 | 0.202 | +0.076 | 1.4974 | 0.0519 | 83 |
| IQ | **51.85** | 22.22 | 14.81 | 14.81 | 0.183 | -0.012 | 0.7446 | 0.0258 | 83 |
| AAPL | **40.74** | 11.11 | 25.93 | 3.70 | 0.386 | +0.180 | 0.3163 | 0.0110 | 83 |
| AVGO | **40.74** | 3.70 | 29.63 | 7.41 | 0.529 | +0.398 | 0.5431 | 0.0188 | 83 |
| IT | **22.22** | 7.41 | 3.70 | 11.11 | 0.423 | -2.136 | 0.7444 | 0.0258 | 83 |

## Per-ticker FF5 Detail

### VIVK

Status: `insufficient_data` — price history only 2 days


### IVVD

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.0271 (adjusted = 0.0122)
- Alpha (annualized): **+200.29%** (daily = +0.007948, t = +0.98, p = 0.3254)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.2629 | +0.32 | 0.7497  |
| SMB | -0.0165 | -0.01 | 0.9912  |
| HML | -0.4368 | -0.31 | 0.7542  |
| RMW | -3.2376 | -2.09 | 0.0370 * |
| CMA | -0.0535 | -0.03 | 0.9757  |

_Interpretation: Weak profitability; Low explanatory power — likely sentiment-driven_

### MSS

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.0585 (adjusted = 0.0441)
- Alpha (annualized): **-86.06%** (daily = -0.003415, t = -1.02, p = 0.3071)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | -0.0364 | -0.11 | 0.9150  |
| SMB | +0.6467 | +1.04 | 0.2971  |
| HML | -1.6101 | -2.79 | 0.0055 ** |
| RMW | -1.0057 | -1.57 | 0.1167  |
| CMA | +0.9992 | +1.37 | 0.1705  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### AKAN

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.0586 (adjusted = 0.0442)
- Alpha (annualized): **-225.54%** (daily = -0.008950, t = -2.31, p = 0.0214)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.0376 | +0.10 | 0.9243  |
| SMB | -0.0166 | -0.02 | 0.9815  |
| HML | -0.7642 | -1.14 | 0.2541  |
| RMW | -2.2127 | -2.98 | 0.0031 ** |
| CMA | +1.7942 | +2.13 | 0.0342 * |

_Interpretation: Growth tilt; Weak profitability; Conservative investment; Significant negative alpha; Modest factor fit_

### AAPL

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.5700 (adjusted = 0.5634)
- Alpha (annualized): **+3.31%** (daily = +0.000131, t = +0.19, p = 0.8515)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.4036 | +19.65 | 0.0000 *** |
| SMB | -0.0856 | -0.66 | 0.5101  |
| HML | +0.0696 | +0.58 | 0.5656  |
| RMW | +0.7897 | +5.89 | 0.0000 *** |
| CMA | +0.0812 | +0.53 | 0.5951  |

_Interpretation: Robust profitability_

### BYND

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.0274 (adjusted = 0.0125)
- Alpha (annualized): **-17.34%** (daily = -0.000688, t = -0.10, p = 0.9221)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.9596 | +1.34 | 0.1823  |
| SMB | +0.7897 | +0.61 | 0.5455  |
| HML | +0.0170 | +0.01 | 0.9888  |
| RMW | -1.3272 | -0.98 | 0.3255  |
| CMA | +2.1814 | +1.42 | 0.1557  |

_Interpretation: Small-cap tilt; Weak profitability; Conservative investment; Low explanatory power — likely sentiment-driven_

### AVGO

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.4628 (adjusted = 0.4545)
- Alpha (annualized): **+68.99%** (daily = +0.002738, t = +1.90, p = 0.0578)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5438 | +10.52 | 0.0000 *** |
| SMB | -0.1096 | -0.41 | 0.6813  |
| HML | -1.4883 | -5.99 | 0.0000 *** |
| RMW | +0.0691 | +0.25 | 0.8020  |
| CMA | -0.1106 | -0.35 | 0.7243  |

_Interpretation: Growth tilt_

### IT

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1313 (adjusted = 0.1180)
- Alpha (annualized): **-81.44%** (daily = -0.003232, t = -2.21, p = 0.0281)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8148 | +5.45 | 0.0000 *** |
| SMB | +0.4039 | +1.49 | 0.1381  |
| HML | -0.2323 | -0.92 | 0.3593  |
| RMW | +0.2016 | +0.72 | 0.4731  |
| CMA | +0.0849 | +0.27 | 0.7904  |

_Interpretation: Significant negative alpha; Modest factor fit_

### IQ

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1789 (adjusted = 0.1663)
- Alpha (annualized): **-33.12%** (daily = -0.001314, t = -0.73, p = 0.4630)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.1325 | +6.20 | 0.0000 *** |
| SMB | +0.3239 | +0.98 | 0.3296  |
| HML | +0.1973 | +0.64 | 0.5235  |
| RMW | -0.5018 | -1.46 | 0.1440  |
| CMA | +0.0166 | +0.04 | 0.9661  |

_Interpretation: Weak profitability; Modest factor fit_

### INTC

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.2909 (adjusted = 0.2800)
- Alpha (annualized): **+26.14%** (daily = +0.001037, t = +0.53, p = 0.5938)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5527 | +7.83 | 0.0000 *** |
| SMB | -0.3999 | -1.11 | 0.2680  |
| HML | +1.5481 | +4.61 | 0.0000 *** |
| RMW | -1.8860 | -5.07 | 0.0000 *** |
| CMA | +0.2343 | +0.55 | 0.5803  |

_Interpretation: Value tilt; Weak profitability_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._