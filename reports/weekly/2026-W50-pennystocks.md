# Weekly Report — `pennystocks` — 2026-W50

Generated: 2026-12-07  ·  Source: `apewisdom:pennystocks`  ·  Lookback: 7 days

[← Back to dashboard](2026-W50.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| LAES | +296.80% | +1.742 | +0.973 | -1.166 | -3.159 | +0.971 | 0.104 | 328 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| LOOP | +53.78% | +0.841 | +0.692 | -0.637 | -0.112 | -0.041 | 0.051 | 328 | Small-cap tilt; Growth tilt; Modest factor fit |
| RS | -5.06% | +0.844 | +0.583 | +0.439 | +0.322 | +0.421 | 0.431 | 328 | Small-cap tilt |
| SRFM | -18.25% | +1.227 | +1.753 | -1.107 | -4.023 | +1.787 | 0.190 | 328 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| SPCE | -43.19% | +0.803 | +1.767 | -0.900 | -1.815 | -0.163 | 0.253 | 328 | Small-cap tilt; Growth tilt; Weak profitability |
| AIXI | +137.74% | +2.692 | -2.502 | +4.598 | -5.333 | +3.932 | 0.019 | 328 | Large-cap tilt; Value tilt; Weak profitability; Conservative investment; Low explanatory power — likely sentiment-driven |
| ALL | -10.06% | +0.702 | -0.260 | +0.896 | +0.323 | -0.125 | 0.230 | 328 | Value tilt |
| AAPL | +2.36% | +1.403 | -0.085 | +0.076 | +0.784 | +0.082 | 0.570 | 328 | Robust profitability |
| GL | +6.81% | +0.876 | -0.266 | +0.709 | -0.007 | +0.067 | 0.359 | 328 | Value tilt |
| IBM | +0.76% | +0.848 | +0.170 | +0.237 | +0.007 | -0.187 | 0.207 | 328 | Neutral profile |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| AIXI | **96.67** | 30.00 | 33.33 | 33.33 | 0.065 | +6.995 | 20.6963 | 0.7005 | 78 |
| LOOP | **73.33** | 33.33 | 20.00 | 20.00 | 0.047 | -0.043 | 0.9309 | 0.0315 | 78 |
| SRFM | **66.67** | 26.67 | 10.00 | 30.00 | 0.239 | -0.142 | 1.7040 | 0.0577 | 78 |
| RS | **56.67** | 16.67 | 30.00 | 10.00 | 0.344 | +0.227 | 0.3530 | 0.0119 | 78 |
| LAES | **50.00** | 6.67 | 16.67 | 26.67 | 0.434 | -0.047 | 1.2112 | 0.0410 | 78 |
| SPCE | **50.00** | 3.33 | 23.33 | 23.33 | 0.440 | -0.028 | 0.9817 | 0.0332 | 78 |
| AAPL | **46.67** | 13.33 | 26.67 | 6.67 | 0.392 | +0.190 | 0.3262 | 0.0110 | 78 |
| GL | **40.00** | 23.33 | 13.33 | 3.33 | 0.251 | -0.085 | 0.2958 | 0.0100 | 78 |
| ALL | **40.00** | 20.00 | 6.67 | 13.33 | 0.256 | -0.275 | 0.3857 | 0.0131 | 78 |
| IBM | **30.00** | 10.00 | 3.33 | 16.67 | 0.429 | -1.102 | 0.5859 | 0.0198 | 78 |

## Per-ticker FF5 Detail

### LAES

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.1036 (adjusted = 0.0897)
- Alpha (annualized): **+296.80%** (daily = +0.011778, t = +1.76, p = 0.0789)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.7415 | +2.57 | 0.0107 * |
| SMB | +0.9734 | +0.79 | 0.4330  |
| HML | -1.1655 | -1.01 | 0.3139  |
| RMW | -3.1588 | -2.46 | 0.0142 * |
| CMA | +0.9714 | +0.67 | 0.5033  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### LOOP

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.0508 (adjusted = 0.0360)
- Alpha (annualized): **+53.78%** (daily = +0.002134, t = +0.64, p = 0.5235)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8406 | +2.48 | 0.0137 * |
| SMB | +0.6925 | +1.12 | 0.2650  |
| HML | -0.6372 | -1.10 | 0.2711  |
| RMW | -0.1125 | -0.18 | 0.8608  |
| CMA | -0.0414 | -0.06 | 0.9545  |

_Interpretation: Small-cap tilt; Growth tilt; Modest factor fit_

### RS

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.4308 (adjusted = 0.4220)
- Alpha (annualized): **-5.06%** (daily = -0.000201, t = -0.29, p = 0.7706)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8443 | +12.08 | 0.0000 *** |
| SMB | +0.5833 | +4.57 | 0.0000 *** |
| HML | +0.4391 | +3.69 | 0.0003 *** |
| RMW | +0.3225 | +2.44 | 0.0152 * |
| CMA | +0.4206 | +2.82 | 0.0052 ** |

_Interpretation: Small-cap tilt_

### SRFM

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.1899 (adjusted = 0.1773)
- Alpha (annualized): **-18.25%** (daily = -0.000724, t = -0.15, p = 0.8838)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.2265 | +2.44 | 0.0151 * |
| SMB | +1.7531 | +1.91 | 0.0571  |
| HML | -1.1065 | -1.29 | 0.1969  |
| RMW | -4.0231 | -4.24 | 0.0000 *** |
| CMA | +1.7871 | +1.66 | 0.0969  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### SPCE

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.2525 (adjusted = 0.2409)
- Alpha (annualized): **-43.19%** (daily = -0.001714, t = -0.68, p = 0.4998)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8032 | +3.12 | 0.0020 ** |
| SMB | +1.7665 | +3.75 | 0.0002 *** |
| HML | -0.9003 | -2.05 | 0.0410 * |
| RMW | -1.8147 | -3.73 | 0.0002 *** |
| CMA | -0.1626 | -0.30 | 0.7679  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability_

### AIXI

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.0193 (adjusted = 0.0041)
- Alpha (annualized): **+137.74%** (daily = +0.005466, t = +0.27, p = 0.7838)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +2.6920 | +1.33 | 0.1834  |
| SMB | -2.5021 | -0.68 | 0.4986  |
| HML | +4.5977 | +1.34 | 0.1826  |
| RMW | -5.3325 | -1.40 | 0.1634  |
| CMA | +3.9316 | +0.91 | 0.3632  |

_Interpretation: Large-cap tilt; Value tilt; Weak profitability; Conservative investment; Low explanatory power — likely sentiment-driven_

### ALL

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.2302 (adjusted = 0.2183)
- Alpha (annualized): **-10.06%** (daily = -0.000399, t = -0.50, p = 0.6168)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.7021 | +8.68 | 0.0000 *** |
| SMB | -0.2601 | -1.76 | 0.0797  |
| HML | +0.8960 | +6.50 | 0.0000 *** |
| RMW | +0.3226 | +2.11 | 0.0357 * |
| CMA | -0.1253 | -0.72 | 0.4693  |

_Interpretation: Value tilt_

### AAPL

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.5699 (adjusted = 0.5632)
- Alpha (annualized): **+2.36%** (daily = +0.000094, t = +0.13, p = 0.8948)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.4034 | +19.52 | 0.0000 *** |
| SMB | -0.0852 | -0.65 | 0.5176  |
| HML | +0.0763 | +0.62 | 0.5342  |
| RMW | +0.7843 | +5.77 | 0.0000 *** |
| CMA | +0.0818 | +0.53 | 0.5949  |

_Interpretation: Robust profitability_

### GL

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.3593 (adjusted = 0.3493)
- Alpha (annualized): **+6.81%** (daily = +0.000270, t = +0.40, p = 0.6930)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8755 | +12.61 | 0.0000 *** |
| SMB | -0.2660 | -2.10 | 0.0369 * |
| HML | +0.7092 | +5.99 | 0.0000 *** |
| RMW | -0.0074 | -0.06 | 0.9552  |
| CMA | +0.0671 | +0.45 | 0.6513  |

_Interpretation: Value tilt_

### IBM

- Period: `2024-12-06` to `2026-03-31` (328 obs)
- R² = 0.2072 (adjusted = 0.1948)
- Alpha (annualized): **+0.76%** (daily = +0.000030, t = +0.03, p = 0.9772)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8476 | +7.90 | 0.0000 *** |
| SMB | +0.1702 | +0.87 | 0.3861  |
| HML | +0.2371 | +1.30 | 0.1955  |
| RMW | +0.0075 | +0.04 | 0.9706  |
| CMA | -0.1866 | -0.81 | 0.4164  |

_Interpretation: Neutral profile_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._