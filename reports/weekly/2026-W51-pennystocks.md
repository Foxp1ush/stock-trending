# Weekly Report — `pennystocks` — 2026-W51

Generated: 2026-12-14  ·  Source: `apewisdom:pennystocks`  ·  Lookback: 7 days

[← Back to dashboard](2026-W51.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| MOBX | +409.02% | -0.250 | +4.583 | -5.314 | +7.273 | -1.204 | 0.019 | 323 | Small-cap tilt; Growth tilt; Robust profitability; Aggressive investment; Low explanatory power — likely sentiment-driven |
| LAES | +123.59% | +1.474 | +1.035 | -1.036 | -4.166 | +1.931 | 0.168 | 323 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| AUID | -51.61% | +0.579 | +1.847 | +0.101 | -1.481 | +0.942 | 0.067 | 323 | Small-cap tilt; Weak profitability; Conservative investment; Modest factor fit |
| DRTS | +71.75% | +0.736 | +0.929 | +0.421 | -0.559 | -0.209 | 0.105 | 323 | Small-cap tilt; Weak profitability; Modest factor fit |
| ET | -6.75% | +0.753 | -0.294 | +0.349 | -0.366 | +0.481 | 0.344 | 323 | Neutral profile |
| NRXP | +90.65% | +0.459 | +0.385 | -0.356 | -1.646 | +0.461 | 0.048 | 323 | Weak profitability; Low explanatory power — likely sentiment-driven |
| NVDA | +27.50% | +1.555 | -0.837 | -1.389 | -0.284 | +1.206 | 0.679 | 323 | Large-cap tilt; Growth tilt; Conservative investment |
| GL | +7.61% | +0.871 | -0.263 | +0.706 | -0.013 | +0.061 | 0.358 | 323 | Value tilt |
| HAS | +35.39% | +1.135 | +0.808 | +0.075 | +0.605 | +0.362 | 0.408 | 323 | Small-cap tilt; Robust profitability |
| GOOG | +38.63% | +0.994 | +0.138 | -0.538 | +0.394 | -0.601 | 0.465 | 323 | Growth tilt; Aggressive investment |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| NRXP | **80.00** | 23.33 | 30.00 | 26.67 | 0.236 | +0.631 | 1.4651 | 0.0483 | 73 |
| AUID | **73.33** | 33.33 | 10.00 | 30.00 | 0.067 | -0.334 | 3.0899 | 0.1020 | 73 |
| MOBX | **63.33** | 26.67 | 3.33 | 33.33 | 0.174 | -10.408 | 17.5319 | 0.5785 | 73 |
| ET | **56.67** | 30.00 | 23.33 | 3.33 | 0.164 | -0.054 | 0.2874 | 0.0095 | 73 |
| NVDA | **50.00** | 3.33 | 33.33 | 13.33 | 0.719 | +0.632 | 0.3674 | 0.0121 | 73 |
| LAES | **46.67** | 10.00 | 16.67 | 20.00 | 0.438 | -0.220 | 1.2521 | 0.0413 | 73 |
| HAS | **46.67** | 16.67 | 13.33 | 16.67 | 0.306 | -0.221 | 0.4640 | 0.0153 | 73 |
| GL | **46.67** | 20.00 | 20.00 | 6.67 | 0.249 | -0.057 | 0.2947 | 0.0097 | 73 |
| GOOG | **43.33** | 6.67 | 26.67 | 10.00 | 0.514 | +0.147 | 0.3267 | 0.0108 | 73 |
| DRTS | **43.33** | 13.33 | 6.67 | 23.33 | 0.308 | -0.428 | 1.2717 | 0.0420 | 73 |

## Per-ticker FF5 Detail

### MOBX

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.0195 (adjusted = 0.0040)
- Alpha (annualized): **+409.02%** (daily = +0.016231, t = +0.93, p = 0.3510)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | -0.2498 | -0.14 | 0.8866  |
| SMB | +4.5834 | +1.42 | 0.1566  |
| HML | -5.3143 | -1.78 | 0.0765  |
| RMW | +7.2732 | +2.17 | 0.0307 * |
| CMA | -1.2045 | -0.32 | 0.7494  |

_Interpretation: Small-cap tilt; Growth tilt; Robust profitability; Aggressive investment; Low explanatory power — likely sentiment-driven_

### LAES

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.1678 (adjusted = 0.1547)
- Alpha (annualized): **+123.59%** (daily = +0.004904, t = +0.90, p = 0.3702)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.4738 | +2.68 | 0.0078 ** |
| SMB | +1.0353 | +1.02 | 0.3085  |
| HML | -1.0356 | -1.10 | 0.2716  |
| RMW | -4.1656 | -3.95 | 0.0001 *** |
| CMA | +1.9308 | +1.63 | 0.1042  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### AUID

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.0667 (adjusted = 0.0520)
- Alpha (annualized): **-51.61%** (daily = -0.002048, t = -0.45, p = 0.6501)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.5795 | +1.28 | 0.2032  |
| SMB | +1.8469 | +2.20 | 0.0282 * |
| HML | +0.1013 | +0.13 | 0.8962  |
| RMW | -1.4810 | -1.70 | 0.0896  |
| CMA | +0.9424 | +0.96 | 0.3361  |

_Interpretation: Small-cap tilt; Weak profitability; Conservative investment; Modest factor fit_

### DRTS

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.1050 (adjusted = 0.0908)
- Alpha (annualized): **+71.75%** (daily = +0.002847, t = +1.32, p = 0.1876)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7362 | +3.39 | 0.0008 *** |
| SMB | +0.9290 | +2.32 | 0.0210 * |
| HML | +0.4214 | +1.14 | 0.2569  |
| RMW | -0.5589 | -1.34 | 0.1798  |
| CMA | -0.2094 | -0.45 | 0.6545  |

_Interpretation: Small-cap tilt; Weak profitability; Modest factor fit_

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

### NRXP

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.0476 (adjusted = 0.0325)
- Alpha (annualized): **+90.65%** (daily = +0.003597, t = +0.90, p = 0.3693)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.4593 | +1.14 | 0.2554  |
| SMB | +0.3854 | +0.52 | 0.6044  |
| HML | -0.3561 | -0.52 | 0.6053  |
| RMW | -1.6461 | -2.13 | 0.0336 * |
| CMA | +0.4609 | +0.53 | 0.5956  |

_Interpretation: Weak profitability; Low explanatory power — likely sentiment-driven_

### NVDA

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.6795 (adjusted = 0.6744)
- Alpha (annualized): **+27.50%** (daily = +0.001091, t = +1.15, p = 0.2498)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5549 | +16.30 | 0.0000 *** |
| SMB | -0.8370 | -4.76 | 0.0000 *** |
| HML | -1.3886 | -8.53 | 0.0000 *** |
| RMW | -0.2845 | -1.56 | 0.1201  |
| CMA | +1.2059 | +5.87 | 0.0000 *** |

_Interpretation: Large-cap tilt; Growth tilt; Conservative investment_

### GL

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.3577 (adjusted = 0.3476)
- Alpha (annualized): **+7.61%** (daily = +0.000302, t = +0.43, p = 0.6639)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8713 | +12.46 | 0.0000 *** |
| SMB | -0.2628 | -2.04 | 0.0423 * |
| HML | +0.7064 | +5.91 | 0.0000 *** |
| RMW | -0.0128 | -0.10 | 0.9238  |
| CMA | +0.0609 | +0.40 | 0.6859  |

_Interpretation: Value tilt_

### HAS

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.4077 (adjusted = 0.3984)
- Alpha (annualized): **+35.39%** (daily = +0.001404, t = +1.49, p = 0.1383)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.1349 | +11.92 | 0.0000 *** |
| SMB | +0.8078 | +4.60 | 0.0000 *** |
| HML | +0.0753 | +0.46 | 0.6436  |
| RMW | +0.6045 | +3.32 | 0.0010 ** |
| CMA | +0.3616 | +1.76 | 0.0787  |

_Interpretation: Small-cap tilt; Robust profitability_

### GOOG

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.4651 (adjusted = 0.4567)
- Alpha (annualized): **+38.63%** (daily = +0.001533, t = +1.92, p = 0.0562)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.9938 | +12.33 | 0.0000 *** |
| SMB | +0.1383 | +0.93 | 0.3528  |
| HML | -0.5382 | -3.91 | 0.0001 *** |
| RMW | +0.3943 | +2.56 | 0.0110 * |
| CMA | -0.6005 | -3.46 | 0.0006 *** |

_Interpretation: Growth tilt; Aggressive investment_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._