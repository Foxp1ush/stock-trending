# Weekly Report — `wallstreetbets` — 2026-W49

Generated: 2026-11-30  ·  Source: `apewisdom:wallstreetbets`  ·  Lookback: 7 days

[← Back to dashboard](2026-W49.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| NVDA | +23.82% | +1.565 | -0.865 | -1.367 | -0.289 | +1.233 | 0.680 | 332 | Large-cap tilt; Growth tilt; Conservative investment |
| MU | +96.00% | +1.968 | -0.379 | -0.153 | -1.005 | +0.175 | 0.407 | 332 | Weak profitability; Significant positive alpha |
| AMD | +26.79% | +1.599 | -0.606 | -0.433 | -1.667 | -0.265 | 0.488 | 332 | Large-cap tilt; Weak profitability |
| SNDK | +277.05% | +2.357 | -0.019 | +0.847 | -1.260 | -1.283 | 0.249 | 282 | Value tilt; Weak profitability; Aggressive investment; Significant positive alpha |
| DTE | +2.28% | +0.340 | -0.218 | +0.587 | -0.196 | +0.064 | 0.168 | 332 | Value tilt; Modest factor fit |
| DELL | +25.88% | +1.580 | -0.057 | -0.518 | -0.308 | +1.131 | 0.389 | 332 | Growth tilt; Conservative investment |
| AAPL | +3.31% | +1.404 | -0.086 | +0.070 | +0.790 | +0.081 | 0.570 | 332 | Robust profitability |
| NBIS | +182.46% | +1.673 | +0.492 | -2.463 | -1.881 | +0.094 | 0.304 | 332 | Growth tilt; Weak profitability; Significant positive alpha |
| ET | -8.01% | +0.759 | -0.306 | +0.373 | -0.374 | +0.462 | 0.342 | 332 | Neutral profile |
| AM | +19.85% | +0.573 | -0.415 | +0.372 | -0.326 | +0.205 | 0.186 | 332 | Modest factor fit |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| SNDK | **86.67** | 20.00 | 33.33 | 33.33 | 0.281 | +2.379 | 1.6747 | 0.0580 | 83 |
| MU | **73.33** | 16.67 | 30.00 | 26.67 | 0.342 | +1.111 | 1.0451 | 0.0362 | 83 |
| NBIS | **66.67** | 10.00 | 26.67 | 30.00 | 0.489 | +1.073 | 1.3100 | 0.0454 | 83 |
| AM | **63.33** | 33.33 | 13.33 | 16.67 | 0.030 | +0.178 | 0.3609 | 0.0125 | 83 |
| DELL | **50.00** | 23.33 | 3.33 | 23.33 | 0.184 | -0.080 | 1.0005 | 0.0347 | 83 |
| AMD | **50.00** | 6.67 | 23.33 | 20.00 | 0.585 | +1.020 | 0.6851 | 0.0237 | 83 |
| DTE | **46.67** | 30.00 | 10.00 | 6.67 | 0.079 | +0.029 | 0.2937 | 0.0102 | 83 |
| AAPL | **40.00** | 13.33 | 16.67 | 10.00 | 0.386 | +0.180 | 0.3163 | 0.0110 | 83 |
| ET | **36.67** | 26.67 | 6.67 | 3.33 | 0.134 | -0.006 | 0.2732 | 0.0095 | 83 |
| NVDA | **36.67** | 3.33 | 20.00 | 13.33 | 0.700 | +0.647 | 0.3499 | 0.0121 | 83 |

## Per-ticker FF5 Detail

### NVDA

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.6799 (adjusted = 0.6749)
- Alpha (annualized): **+23.82%** (daily = +0.000945, t = +1.02, p = 0.3077)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5649 | +16.58 | 0.0000 *** |
| SMB | -0.8651 | -5.04 | 0.0000 *** |
| HML | -1.3666 | -8.55 | 0.0000 *** |
| RMW | -0.2892 | -1.63 | 0.1036  |
| CMA | +1.2333 | +6.12 | 0.0000 *** |

_Interpretation: Large-cap tilt; Growth tilt; Conservative investment_

### MU

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.4068 (adjusted = 0.3977)
- Alpha (annualized): **+96.00%** (daily = +0.003810, t = +2.15, p = 0.0320)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.9679 | +10.90 | 0.0000 *** |
| SMB | -0.3787 | -1.15 | 0.2492  |
| HML | -0.1528 | -0.50 | 0.6174  |
| RMW | -1.0047 | -2.97 | 0.0032 ** |
| CMA | +0.1749 | +0.45 | 0.6502  |

_Interpretation: Weak profitability; Significant positive alpha_

### AMD

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.4876 (adjusted = 0.4798)
- Alpha (annualized): **+26.79%** (daily = +0.001063, t = +0.70, p = 0.4828)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5994 | +10.36 | 0.0000 *** |
| SMB | -0.6058 | -2.16 | 0.0316 * |
| HML | -0.4333 | -1.66 | 0.0982  |
| RMW | -1.6666 | -5.75 | 0.0000 *** |
| CMA | -0.2654 | -0.81 | 0.4212  |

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

### DTE

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1683 (adjusted = 0.1555)
- Alpha (annualized): **+2.28%** (daily = +0.000091, t = +0.17, p = 0.8689)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.3404 | +6.08 | 0.0000 *** |
| SMB | -0.2180 | -2.14 | 0.0329 * |
| HML | +0.5872 | +6.20 | 0.0000 *** |
| RMW | -0.1956 | -1.86 | 0.0635  |
| CMA | +0.0644 | +0.54 | 0.5903  |

_Interpretation: Value tilt; Modest factor fit_

### DELL

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.3887 (adjusted = 0.3794)
- Alpha (annualized): **+25.88%** (daily = +0.001027, t = +0.70, p = 0.4859)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5799 | +10.52 | 0.0000 *** |
| SMB | -0.0571 | -0.21 | 0.8344  |
| HML | -0.5182 | -2.04 | 0.0424 * |
| RMW | -0.3080 | -1.09 | 0.2755  |
| CMA | +1.1312 | +3.53 | 0.0005 *** |

_Interpretation: Growth tilt; Conservative investment_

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

### NBIS

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.3039 (adjusted = 0.2932)
- Alpha (annualized): **+182.46%** (daily = +0.007241, t = +2.21, p = 0.0278)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.6728 | +5.00 | 0.0000 *** |
| SMB | +0.4917 | +0.81 | 0.4190  |
| HML | -2.4634 | -4.35 | 0.0000 *** |
| RMW | -1.8812 | -3.00 | 0.0029 ** |
| CMA | +0.0942 | +0.13 | 0.8951  |

_Interpretation: Growth tilt; Weak profitability; Significant positive alpha_

### ET

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.3419 (adjusted = 0.3318)
- Alpha (annualized): **-8.01%** (daily = -0.000318, t = -0.45, p = 0.6509)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7594 | +10.61 | 0.0000 *** |
| SMB | -0.3061 | -2.35 | 0.0192 * |
| HML | +0.3731 | +3.08 | 0.0023 ** |
| RMW | -0.3742 | -2.79 | 0.0057 ** |
| CMA | +0.4625 | +3.03 | 0.0027 ** |

_Interpretation: Neutral profile_

### AM

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1862 (adjusted = 0.1738)
- Alpha (annualized): **+19.85%** (daily = +0.000788, t = +1.02, p = 0.3105)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.5729 | +7.24 | 0.0000 *** |
| SMB | -0.4155 | -2.89 | 0.0041 ** |
| HML | +0.3717 | +2.77 | 0.0058 ** |
| RMW | -0.3258 | -2.19 | 0.0290 * |
| CMA | +0.2050 | +1.21 | 0.2260  |

_Interpretation: Modest factor fit_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._