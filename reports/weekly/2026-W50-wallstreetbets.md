# Weekly Report — `wallstreetbets` — 2026-W50

Generated: 2026-12-07  ·  Source: `apewisdom:wallstreetbets`  ·  Lookback: 7 days

[← Back to dashboard](2026-W50.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| NVDA | +23.89% | +1.565 | -0.860 | -1.371 | -0.285 | +1.232 | 0.679 | 328 | Large-cap tilt; Growth tilt; Conservative investment |
| MSTR | -71.53% | +1.663 | +0.553 | -0.543 | -2.140 | -0.301 | 0.390 | 328 | Small-cap tilt; Growth tilt; Weak profitability |
| MU | +96.07% | +1.971 | -0.393 | -0.136 | -1.007 | +0.172 | 0.406 | 328 | Weak profitability; Significant positive alpha |
| AMD | +26.11% | +1.596 | -0.649 | -0.418 | -1.720 | -0.233 | 0.490 | 328 | Large-cap tilt; Weak profitability |
| SNDK | +277.05% | +2.357 | -0.019 | +0.847 | -1.260 | -1.283 | 0.249 | 282 | Value tilt; Weak profitability; Aggressive investment; Significant positive alpha |
| TSLA | +5.78% | +2.124 | -0.072 | -0.154 | -0.314 | -0.783 | 0.499 | 328 | Aggressive investment |
| DTE | +4.18% | +0.341 | -0.212 | +0.575 | -0.183 | +0.058 | 0.165 | 328 | Value tilt; Modest factor fit |
| GOOGL | +47.72% | +1.017 | +0.186 | -0.574 | +0.509 | -0.703 | 0.455 | 328 | Growth tilt; Robust profitability; Aggressive investment; Significant positive alpha |
| GOOG | +46.36% | +1.007 | +0.188 | -0.564 | +0.482 | -0.685 | 0.460 | 328 | Growth tilt; Aggressive investment; Significant positive alpha |
| NBIS | +155.62% | +1.666 | +0.428 | -2.272 | -2.062 | +0.160 | 0.306 | 328 | Growth tilt; Weak profitability |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| SNDK | **96.67** | 30.00 | 33.33 | 33.33 | 0.283 | +2.274 | 1.7171 | 0.0581 | 78 |
| MU | **80.00** | 26.67 | 30.00 | 23.33 | 0.355 | +1.142 | 1.0797 | 0.0365 | 78 |
| NBIS | **63.33** | 10.00 | 23.33 | 30.00 | 0.521 | +1.045 | 1.3224 | 0.0448 | 78 |
| AMD | **53.33** | 6.67 | 26.67 | 20.00 | 0.607 | +1.049 | 0.7018 | 0.0238 | 78 |
| MSTR | **53.33** | 23.33 | 3.33 | 26.67 | 0.412 | -0.738 | 1.2314 | 0.0417 | 78 |
| DTE | **46.67** | 33.33 | 10.00 | 3.33 | 0.056 | +0.010 | 0.2911 | 0.0099 | 78 |
| TSLA | **43.33** | 20.00 | 6.67 | 16.67 | 0.413 | -0.046 | 0.5252 | 0.0178 | 78 |
| GOOGL | **40.00** | 16.67 | 13.33 | 10.00 | 0.466 | +0.121 | 0.3424 | 0.0116 | 78 |
| NVDA | **36.67** | 3.33 | 20.00 | 13.33 | 0.717 | +0.650 | 0.3550 | 0.0120 | 78 |
| GOOG | **36.67** | 13.33 | 16.67 | 6.67 | 0.479 | +0.134 | 0.3306 | 0.0112 | 78 |

## Per-ticker FF5 Detail

### NVDA

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.6785 (adjusted = 0.6736)
- Alpha (annualized): **+23.89%** (daily = +0.000948, t = +1.01, p = 0.3124)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5647 | +16.46 | 0.0000 *** |
| SMB | -0.8597 | -4.94 | 0.0000 *** |
| HML | -1.3708 | -8.46 | 0.0000 *** |
| RMW | -0.2846 | -1.58 | 0.1143  |
| CMA | +1.2315 | +6.06 | 0.0000 *** |

_Interpretation: Large-cap tilt; Growth tilt; Conservative investment_

### MSTR

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.3899 (adjusted = 0.3804)
- Alpha (annualized): **-71.53%** (daily = -0.002838, t = -1.28, p = 0.2023)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.6626 | +7.38 | 0.0000 *** |
| SMB | +0.5533 | +1.34 | 0.1805  |
| HML | -0.5427 | -1.41 | 0.1587  |
| RMW | -2.1401 | -5.02 | 0.0000 *** |
| CMA | -0.3009 | -0.62 | 0.5329  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability_

### MU

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.4058 (adjusted = 0.3966)
- Alpha (annualized): **+96.07%** (daily = +0.003812, t = +2.13, p = 0.0340)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.9709 | +10.85 | 0.0000 *** |
| SMB | -0.3929 | -1.18 | 0.2378  |
| HML | -0.1358 | -0.44 | 0.6612  |
| RMW | -1.0074 | -2.93 | 0.0036 ** |
| CMA | +0.1717 | +0.44 | 0.6588  |

_Interpretation: Weak profitability; Significant positive alpha_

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

### SNDK

- Period: `2025-02-14` to `2026-03-31` (282 obs)
- R² = 0.2490 (adjusted = 0.2354)
- Alpha (annualized): **+277.05%** (daily = +0.010994, t = +3.31, p = 0.0011)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +2.3574 | +7.20 | 0.0000 *** |
| SMB | -0.0193 | -0.03 | 0.9748  |
| HML | +0.8466 | +1.41 | 0.1591  |
| RMW | -1.2601 | -1.98 | 0.0485 * |
| CMA | -1.2831 | -1.62 | 0.1062  |

_Interpretation: Value tilt; Weak profitability; Aggressive investment; Significant positive alpha_

### TSLA

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.4989 (adjusted = 0.4912)
- Alpha (annualized): **+5.78%** (daily = +0.000229, t = +0.15, p = 0.8782)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +2.1243 | +14.01 | 0.0000 *** |
| SMB | -0.0720 | -0.26 | 0.7954  |
| HML | -0.1537 | -0.59 | 0.5526  |
| RMW | -0.3135 | -1.09 | 0.2751  |
| CMA | -0.7829 | -2.41 | 0.0163 * |

_Interpretation: Aggressive investment_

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

### GOOGL

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.4548 (adjusted = 0.4463)
- Alpha (annualized): **+47.72%** (daily = +0.001894, t = +2.29, p = 0.0225)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.0171 | +12.14 | 0.0000 *** |
| SMB | +0.1857 | +1.21 | 0.2264  |
| HML | -0.5742 | -4.02 | 0.0001 *** |
| RMW | +0.5086 | +3.21 | 0.0015 ** |
| CMA | -0.7028 | -3.92 | 0.0001 *** |

_Interpretation: Growth tilt; Robust profitability; Aggressive investment; Significant positive alpha_

### GOOG

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.4604 (adjusted = 0.4521)
- Alpha (annualized): **+46.36%** (daily = +0.001840, t = +2.27, p = 0.0236)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.0070 | +12.27 | 0.0000 *** |
| SMB | +0.1880 | +1.25 | 0.2113  |
| HML | -0.5638 | -4.03 | 0.0001 *** |
| RMW | +0.4823 | +3.11 | 0.0020 ** |
| CMA | -0.6846 | -3.90 | 0.0001 *** |

_Interpretation: Growth tilt; Aggressive investment; Significant positive alpha_

### NBIS

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.3058 (adjusted = 0.2951)
- Alpha (annualized): **+155.62%** (daily = +0.006175, t = +1.90, p = 0.0589)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.6663 | +5.04 | 0.0000 *** |
| SMB | +0.4279 | +0.71 | 0.4795  |
| HML | -2.2725 | -4.03 | 0.0001 *** |
| RMW | -2.0616 | -3.30 | 0.0011 ** |
| CMA | +0.1598 | +0.23 | 0.8212  |

_Interpretation: Growth tilt; Weak profitability_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._