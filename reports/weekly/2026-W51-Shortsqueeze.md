# Weekly Report — `Shortsqueeze` — 2026-W51

Generated: 2026-12-14  ·  Source: `apewisdom:Shortsqueeze`  ·  Lookback: 7 days

[← Back to dashboard](2026-W51.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| IBKR | +16.83% | +1.574 | -0.574 | +0.184 | -1.067 | +0.234 | 0.561 | 323 | Large-cap tilt; Weak profitability |
| ALL | -5.27% | +0.707 | -0.234 | +0.888 | +0.381 | -0.162 | 0.234 | 323 | Value tilt |
| AAPL | +0.63% | +1.411 | -0.097 | +0.080 | +0.773 | +0.083 | 0.576 | 323 | Robust profitability |
| AMC | -101.01% | +0.795 | +0.582 | -0.613 | -0.124 | +0.582 | 0.141 | 323 | Small-cap tilt; Growth tilt; Conservative investment; Significant negative alpha; Modest factor fit |
| AMD | +32.32% | +1.580 | -0.585 | -0.467 | -1.711 | -0.278 | 0.492 | 323 | Large-cap tilt; Weak profitability |
| API | -5.51% | +0.299 | +0.863 | -1.223 | -1.010 | +0.644 | 0.141 | 323 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| ASTS | +140.89% | +1.366 | +1.325 | -1.318 | -2.735 | -0.507 | 0.337 | 323 | Small-cap tilt; Growth tilt; Weak profitability; Aggressive investment |
| DTE | +4.45% | +0.342 | -0.221 | +0.575 | -0.194 | +0.062 | 0.165 | 323 | Value tilt; Modest factor fit |
| DJT | -94.58% | +1.529 | +0.112 | -0.246 | -0.899 | -0.193 | 0.229 | 323 | Weak profitability |
| ET | -6.75% | +0.753 | -0.294 | +0.349 | -0.366 | +0.481 | 0.344 | 323 | Neutral profile |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| ASTS | **76.67** | 13.33 | 30.00 | 33.33 | 0.394 | +0.428 | 1.7958 | 0.0593 | 73 |
| DTE | **63.33** | 33.33 | 23.33 | 6.67 | 0.065 | -0.007 | 0.3026 | 0.0100 | 73 |
| DJT | **63.33** | 26.67 | 6.67 | 30.00 | 0.187 | -0.394 | 1.7496 | 0.0577 | 73 |
| API | **60.00** | 23.33 | 13.33 | 23.33 | 0.192 | -0.270 | 0.7513 | 0.0248 | 73 |
| AMD | **60.00** | 6.67 | 33.33 | 20.00 | 0.602 | +1.075 | 0.7409 | 0.0244 | 73 |
| ET | **53.33** | 30.00 | 20.00 | 3.33 | 0.164 | -0.054 | 0.2874 | 0.0095 | 73 |
| AMC | **50.00** | 20.00 | 3.33 | 26.67 | 0.223 | -0.925 | 0.9540 | 0.0315 | 73 |
| AAPL | **46.67** | 10.00 | 26.67 | 10.00 | 0.400 | +0.191 | 0.3431 | 0.0113 | 73 |
| ALL | **40.00** | 16.67 | 10.00 | 13.33 | 0.261 | -0.278 | 0.3984 | 0.0131 | 73 |
| IBKR | **36.67** | 3.33 | 16.67 | 16.67 | 0.711 | -0.203 | 0.4234 | 0.0140 | 73 |

## Per-ticker FF5 Detail

### IBKR

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.5607 (adjusted = 0.5538)
- Alpha (annualized): **+16.83%** (daily = +0.000668, t = +0.63, p = 0.5264)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5738 | +14.84 | 0.0000 *** |
| SMB | -0.5744 | -2.94 | 0.0036 ** |
| HML | +0.1841 | +1.02 | 0.3104  |
| RMW | -1.0666 | -5.25 | 0.0000 *** |
| CMA | +0.2336 | +1.02 | 0.3070  |

_Interpretation: Large-cap tilt; Weak profitability_

### ALL

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.2344 (adjusted = 0.2223)
- Alpha (annualized): **-5.27%** (daily = -0.000209, t = -0.26, p = 0.7951)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7065 | +8.73 | 0.0000 *** |
| SMB | -0.2342 | -1.57 | 0.1176  |
| HML | +0.8876 | +6.42 | 0.0000 *** |
| RMW | +0.3812 | +2.46 | 0.0144 * |
| CMA | -0.1618 | -0.93 | 0.3538  |

_Interpretation: Value tilt_

### AAPL

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.5757 (adjusted = 0.5690)
- Alpha (annualized): **+0.63%** (daily = +0.000025, t = +0.04, p = 0.9719)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.4108 | +19.59 | 0.0000 *** |
| SMB | -0.0972 | -0.73 | 0.4647  |
| HML | +0.0797 | +0.65 | 0.5174  |
| RMW | +0.7731 | +5.61 | 0.0000 *** |
| CMA | +0.0828 | +0.53 | 0.5938  |

_Interpretation: Robust profitability_

### AMC

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.1411 (adjusted = 0.1275)
- Alpha (annualized): **-101.01%** (daily = -0.004008, t = -2.20, p = 0.0286)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7952 | +4.33 | 0.0000 *** |
| SMB | +0.5817 | +1.72 | 0.0867  |
| HML | -0.6133 | -1.96 | 0.0514  |
| RMW | -0.1235 | -0.35 | 0.7255  |
| CMA | +0.5818 | +1.47 | 0.1420  |

_Interpretation: Small-cap tilt; Growth tilt; Conservative investment; Significant negative alpha; Modest factor fit_

### AMD

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.4925 (adjusted = 0.4844)
- Alpha (annualized): **+32.32%** (daily = +0.001283, t = +0.83, p = 0.4058)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5802 | +10.18 | 0.0000 *** |
| SMB | -0.5852 | -2.04 | 0.0417 * |
| HML | -0.4666 | -1.76 | 0.0794  |
| RMW | -1.7113 | -5.76 | 0.0000 *** |
| CMA | -0.2782 | -0.83 | 0.4056  |

_Interpretation: Large-cap tilt; Weak profitability_

### API

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.1411 (adjusted = 0.1275)
- Alpha (annualized): **-5.51%** (daily = -0.000219, t = -0.10, p = 0.9209)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.2993 | +1.35 | 0.1780  |
| SMB | +0.8634 | +2.11 | 0.0354 * |
| HML | -1.2231 | -3.23 | 0.0014 ** |
| RMW | -1.0105 | -2.38 | 0.0178 * |
| CMA | +0.6445 | +1.35 | 0.1778  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### ASTS

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.3370 (adjusted = 0.3265)
- Alpha (annualized): **+140.89%** (daily = +0.005591, t = +1.90, p = 0.0585)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.3660 | +4.61 | 0.0000 *** |
| SMB | +1.3247 | +2.42 | 0.0160 * |
| HML | -1.3176 | -2.60 | 0.0097 ** |
| RMW | -2.7352 | -4.82 | 0.0000 *** |
| CMA | -0.5073 | -0.79 | 0.4274  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Aggressive investment_

### DTE

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.1651 (adjusted = 0.1520)
- Alpha (annualized): **+4.45%** (daily = +0.000177, t = +0.31, p = 0.7536)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.3420 | +6.04 | 0.0000 *** |
| SMB | -0.2212 | -2.12 | 0.0349 * |
| HML | +0.5755 | +5.95 | 0.0000 *** |
| RMW | -0.1941 | -1.79 | 0.0744  |
| CMA | +0.0616 | +0.51 | 0.6137  |

_Interpretation: Value tilt; Modest factor fit_

### DJT

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.2289 (adjusted = 0.2167)
- Alpha (annualized): **-94.58%** (daily = -0.003753, t = -1.62, p = 0.1054)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5289 | +6.57 | 0.0000 *** |
| SMB | +0.1124 | +0.26 | 0.7936  |
| HML | -0.2456 | -0.62 | 0.5373  |
| RMW | -0.8986 | -2.02 | 0.0446 * |
| CMA | -0.1935 | -0.39 | 0.6998  |

_Interpretation: Weak profitability_

### ET

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.3442 (adjusted = 0.3339)
- Alpha (annualized): **-6.75%** (daily = -0.000268, t = -0.38, p = 0.7073)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7529 | +10.49 | 0.0000 *** |
| SMB | -0.2937 | -2.22 | 0.0272 * |
| HML | +0.3488 | +2.84 | 0.0047 ** |
| RMW | -0.3659 | -2.66 | 0.0081 ** |
| CMA | +0.4814 | +3.12 | 0.0020 ** |

_Interpretation: Neutral profile_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._