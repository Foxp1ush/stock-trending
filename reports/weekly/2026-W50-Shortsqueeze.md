# Weekly Report — `Shortsqueeze` — 2026-W50

Generated: 2026-12-07  ·  Source: `apewisdom:Shortsqueeze`  ·  Lookback: 7 days

[← Back to dashboard](2026-W50.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| IBKR | +15.35% | +1.581 | -0.600 | +0.197 | -1.078 | +0.247 | 0.563 | 328 | Large-cap tilt; Weak profitability |
| BYND | -11.86% | +0.953 | +0.753 | -0.010 | -1.378 | +2.216 | 0.028 | 328 | Small-cap tilt; Weak profitability; Conservative investment; Low explanatory power — likely sentiment-driven |
| AM | +23.16% | +0.572 | -0.382 | +0.337 | -0.299 | +0.190 | 0.187 | 328 | Modest factor fit |
| DTE | +4.18% | +0.341 | -0.212 | +0.575 | -0.183 | +0.058 | 0.165 | 328 | Value tilt; Modest factor fit |
| ET | -4.61% | +0.756 | -0.297 | +0.342 | -0.369 | +0.464 | 0.345 | 328 | Neutral profile |
| AMD | +26.11% | +1.596 | -0.649 | -0.418 | -1.720 | -0.233 | 0.490 | 328 | Large-cap tilt; Weak profitability |
| AMC | -114.27% | +0.818 | +0.495 | -0.531 | -0.124 | +0.664 | 0.134 | 328 | Growth tilt; Conservative investment; Significant negative alpha; Modest factor fit |
| API | -18.19% | +0.283 | +0.691 | -1.155 | -1.229 | +0.858 | 0.142 | 328 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| ASTS | +143.44% | +1.327 | +1.352 | -1.345 | -2.796 | -0.482 | 0.339 | 328 | Small-cap tilt; Growth tilt; Weak profitability |
| BULL | +82.17% | +1.145 | +0.416 | +1.979 | -3.309 | -0.184 | 0.018 | 328 | Value tilt; Weak profitability; Low explanatory power — likely sentiment-driven |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| ASTS | **76.67** | 13.33 | 30.00 | 33.33 | 0.402 | +0.286 | 1.7243 | 0.0584 | 78 |
| AM | **70.00** | 33.33 | 26.67 | 10.00 | 0.044 | +0.227 | 0.3649 | 0.0123 | 78 |
| API | **60.00** | 23.33 | 13.33 | 23.33 | 0.144 | -0.294 | 0.7499 | 0.0254 | 78 |
| DTE | **60.00** | 30.00 | 23.33 | 6.67 | 0.056 | +0.010 | 0.2911 | 0.0099 | 78 |
| AMD | **60.00** | 6.67 | 33.33 | 20.00 | 0.607 | +1.049 | 0.7018 | 0.0238 | 78 |
| BYND | **56.67** | 16.67 | 10.00 | 30.00 | 0.299 | -0.474 | 1.4286 | 0.0484 | 78 |
| AMC | **50.00** | 20.00 | 3.33 | 26.67 | 0.183 | -0.780 | 0.9307 | 0.0315 | 78 |
| ET | **50.00** | 26.67 | 20.00 | 3.33 | 0.141 | -0.003 | 0.2819 | 0.0095 | 78 |
| IBKR | **33.33** | 3.33 | 16.67 | 13.33 | 0.702 | -0.152 | 0.4124 | 0.0140 | 78 |
| BULL | **33.33** | 10.00 | 6.67 | 16.67 | 0.606 | -0.555 | 0.6598 | 0.0223 | 78 |

## Per-ticker FF5 Detail

### IBKR

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.5631 (adjusted = 0.5563)
- Alpha (annualized): **+15.35%** (daily = +0.000609, t = +0.59, p = 0.5575)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5809 | +15.01 | 0.0000 *** |
| SMB | -0.6000 | -3.12 | 0.0020 ** |
| HML | +0.1967 | +1.10 | 0.2738  |
| RMW | -1.0782 | -5.42 | 0.0000 *** |
| CMA | +0.2470 | +1.10 | 0.2734  |

_Interpretation: Large-cap tilt; Weak profitability_

### BYND

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.0276 (adjusted = 0.0125)
- Alpha (annualized): **-11.86%** (daily = -0.000471, t = -0.07, p = 0.9474)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.9526 | +1.32 | 0.1885  |
| SMB | +0.7528 | +0.57 | 0.5694  |
| HML | -0.0105 | -0.01 | 0.9932  |
| RMW | -1.3779 | -1.01 | 0.3140  |
| CMA | +2.2159 | +1.43 | 0.1526  |

_Interpretation: Small-cap tilt; Weak profitability; Conservative investment; Low explanatory power — likely sentiment-driven_

### AM

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.1868 (adjusted = 0.1742)
- Alpha (annualized): **+23.16%** (daily = +0.000919, t = +1.18, p = 0.2369)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.5715 | +7.26 | 0.0000 *** |
| SMB | -0.3822 | -2.66 | 0.0083 ** |
| HML | +0.3371 | +2.51 | 0.0125 * |
| RMW | -0.2989 | -2.01 | 0.0453 * |
| CMA | +0.1899 | +1.13 | 0.2600  |

_Interpretation: Modest factor fit_

### DTE

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.1647 (adjusted = 0.1517)
- Alpha (annualized): **+4.18%** (daily = +0.000166, t = +0.30, p = 0.7648)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.3409 | +6.07 | 0.0000 *** |
| SMB | -0.2122 | -2.06 | 0.0398 * |
| HML | +0.5751 | +6.00 | 0.0000 *** |
| RMW | -0.1835 | -1.73 | 0.0851  |
| CMA | +0.0584 | +0.49 | 0.6270  |

_Interpretation: Value tilt; Modest factor fit_

### ET

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.3446 (adjusted = 0.3344)
- Alpha (annualized): **-4.61%** (daily = -0.000183, t = -0.26, p = 0.7958)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7565 | +10.57 | 0.0000 *** |
| SMB | -0.2965 | -2.27 | 0.0241 * |
| HML | +0.3419 | +2.80 | 0.0054 ** |
| RMW | -0.3693 | -2.73 | 0.0067 ** |
| CMA | +0.4642 | +3.03 | 0.0026 ** |

_Interpretation: Neutral profile_

### AMD

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.4900 (adjusted = 0.4821)
- Alpha (annualized): **+26.11%** (daily = +0.001036, t = +0.68, p = 0.4976)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5958 | +10.31 | 0.0000 *** |
| SMB | -0.6489 | -2.29 | 0.0226 * |
| HML | -0.4176 | -1.58 | 0.1146  |
| RMW | -1.7204 | -5.88 | 0.0000 *** |
| CMA | -0.2332 | -0.70 | 0.4817  |

_Interpretation: Large-cap tilt; Weak profitability_

### AMC

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.1344 (adjusted = 0.1210)
- Alpha (annualized): **-114.27%** (daily = -0.004534, t = -2.49, p = 0.0133)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8184 | +4.43 | 0.0000 *** |
| SMB | +0.4954 | +1.47 | 0.1436  |
| HML | -0.5309 | -1.69 | 0.0928  |
| RMW | -0.1242 | -0.36 | 0.7224  |
| CMA | +0.6638 | +1.68 | 0.0939  |

_Interpretation: Growth tilt; Conservative investment; Significant negative alpha; Modest factor fit_

### API

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.1416 (adjusted = 0.1283)
- Alpha (annualized): **-18.19%** (daily = -0.000722, t = -0.33, p = 0.7442)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.2825 | +1.26 | 0.2086  |
| SMB | +0.6914 | +1.69 | 0.0928  |
| HML | -1.1546 | -3.02 | 0.0027 ** |
| RMW | -1.2287 | -2.90 | 0.0040 ** |
| CMA | +0.8585 | +1.79 | 0.0743  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### ASTS

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.3392 (adjusted = 0.3289)
- Alpha (annualized): **+143.44%** (daily = +0.005692, t = +1.95, p = 0.0515)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.3274 | +4.49 | 0.0000 *** |
| SMB | +1.3518 | +2.50 | 0.0129 * |
| HML | -1.3452 | -2.67 | 0.0080 ** |
| RMW | -2.7960 | -5.01 | 0.0000 *** |
| CMA | -0.4824 | -0.76 | 0.4457  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability_

### BULL

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.0176 (adjusted = 0.0023)
- Alpha (annualized): **+82.17%** (daily = +0.003261, t = +0.28, p = 0.7833)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.1454 | +0.95 | 0.3414  |
| SMB | +0.4159 | +0.19 | 0.8501  |
| HML | +1.9790 | +0.97 | 0.3348  |
| RMW | -3.3088 | -1.46 | 0.1464  |
| CMA | -0.1838 | -0.07 | 0.9430  |

_Interpretation: Value tilt; Weak profitability; Low explanatory power — likely sentiment-driven_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._