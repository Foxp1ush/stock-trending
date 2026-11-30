# Weekly Report — `Shortsqueeze` — 2026-W49

Generated: 2026-11-30  ·  Source: `apewisdom:Shortsqueeze`  ·  Lookback: 7 days

[← Back to dashboard](2026-W49.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| GME | +1.09% | +0.531 | +0.725 | -0.828 | -0.154 | +0.387 | 0.116 | 332 | Small-cap tilt; Growth tilt; Modest factor fit |
| AMC | -109.69% | +0.830 | +0.458 | -0.497 | -0.109 | +0.638 | 0.130 | 332 | Conservative investment; Significant negative alpha; Modest factor fit |
| AKAN | -225.54% | +0.038 | -0.017 | -0.764 | -2.213 | +1.794 | 0.059 | 332 | Growth tilt; Weak profitability; Conservative investment; Significant negative alpha; Modest factor fit |
| YOU | +56.01% | +0.958 | +0.447 | +0.439 | +0.357 | -0.378 | 0.092 | 332 | Modest factor fit |
| UP | -60.50% | +1.082 | +2.006 | -0.202 | -1.633 | -0.335 | 0.131 | 332 | Small-cap tilt; Weak profitability; Modest factor fit |
| ASTS | +135.98% | +1.341 | +1.325 | -1.257 | -2.776 | -0.507 | 0.335 | 332 | Small-cap tilt; Growth tilt; Weak profitability; Aggressive investment |
| API | -6.08% | +0.313 | +0.537 | -1.091 | -1.182 | +0.834 | 0.127 | 332 | Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| GRRR | +105.85% | +1.269 | -0.055 | -1.083 | -2.840 | +1.752 | 0.149 | 332 | Growth tilt; Weak profitability; Conservative investment; Modest factor fit |
| HTZ | +37.19% | +1.020 | +2.278 | +0.777 | +0.189 | +0.096 | 0.099 | 332 | Small-cap tilt; Value tilt; Modest factor fit |
| IREN | +100.91% | +1.488 | +0.216 | -0.843 | -2.952 | -0.726 | 0.316 | 332 | Growth tilt; Weak profitability; Aggressive investment |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| UP | **76.67** | 16.67 | 30.00 | 30.00 | 0.201 | +0.955 | 2.1384 | 0.0741 | 83 |
| ASTS | **60.00** | 6.67 | 26.67 | 26.67 | 0.403 | +0.295 | 1.7163 | 0.0595 | 83 |
| AKAN | **60.00** | 23.33 | 3.33 | 33.33 | 0.169 | -1.408 | 2.6498 | 0.0918 | 83 |
| IREN | **60.00** | 3.33 | 33.33 | 23.33 | 0.465 | +1.639 | 1.4554 | 0.0504 | 83 |
| GME | **56.67** | 33.33 | 20.00 | 3.33 | 0.120 | -0.216 | 0.6264 | 0.0217 | 83 |
| YOU | **53.33** | 26.67 | 6.67 | 20.00 | 0.151 | -1.321 | 1.4146 | 0.0490 | 83 |
| API | **53.33** | 30.00 | 16.67 | 6.67 | 0.144 | -0.305 | 0.7155 | 0.0248 | 83 |
| GRRR | **50.00** | 10.00 | 23.33 | 16.67 | 0.372 | -0.158 | 1.1819 | 0.0410 | 83 |
| HTZ | **40.00** | 13.33 | 13.33 | 13.33 | 0.300 | -0.481 | 0.9124 | 0.0316 | 83 |
| AMC | **40.00** | 20.00 | 10.00 | 10.00 | 0.177 | -0.678 | 0.8955 | 0.0310 | 83 |

## Per-ticker FF5 Detail

### GME

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1162 (adjusted = 0.1026)
- Alpha (annualized): **+1.09%** (daily = +0.000043, t = +0.02, p = 0.9806)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.5310 | +2.93 | 0.0036 ** |
| SMB | +0.7251 | +2.20 | 0.0283 * |
| HML | -0.8277 | -2.70 | 0.0073 ** |
| RMW | -0.1544 | -0.45 | 0.6500  |
| CMA | +0.3867 | +1.00 | 0.3179  |

_Interpretation: Small-cap tilt; Growth tilt; Modest factor fit_

### AMC

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1300 (adjusted = 0.1167)
- Alpha (annualized): **-109.69%** (daily = -0.004353, t = -2.40, p = 0.0170)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.8301 | +4.48 | 0.0000 *** |
| SMB | +0.4585 | +1.36 | 0.1742  |
| HML | -0.4966 | -1.58 | 0.1142  |
| RMW | -0.1089 | -0.31 | 0.7542  |
| CMA | +0.6384 | +1.61 | 0.1074  |

_Interpretation: Conservative investment; Significant negative alpha; Modest factor fit_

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

### YOU

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.0924 (adjusted = 0.0785)
- Alpha (annualized): **+56.01%** (daily = +0.002222, t = +1.21, p = 0.2273)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.9578 | +5.11 | 0.0000 *** |
| SMB | +0.4473 | +1.31 | 0.1902  |
| HML | +0.4391 | +1.38 | 0.1675  |
| RMW | +0.3567 | +1.01 | 0.3116  |
| CMA | -0.3778 | -0.94 | 0.3460  |

_Interpretation: Modest factor fit_

### UP

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1305 (adjusted = 0.1172)
- Alpha (annualized): **-60.50%** (daily = -0.002401, t = -0.62, p = 0.5333)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.0824 | +2.76 | 0.0062 ** |
| SMB | +2.0061 | +2.81 | 0.0053 ** |
| HML | -0.2019 | -0.30 | 0.7616  |
| RMW | -1.6335 | -2.22 | 0.0274 * |
| CMA | -0.3355 | -0.40 | 0.6894  |

_Interpretation: Small-cap tilt; Weak profitability; Modest factor fit_

### ASTS

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.3349 (adjusted = 0.3247)
- Alpha (annualized): **+135.98%** (daily = +0.005396, t = +1.87, p = 0.0624)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.3414 | +4.55 | 0.0000 *** |
| SMB | +1.3251 | +2.48 | 0.0138 * |
| HML | -1.2574 | -2.52 | 0.0122 * |
| RMW | -2.7763 | -5.02 | 0.0000 *** |
| CMA | -0.5067 | -0.81 | 0.4210  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Aggressive investment_

### API

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1272 (adjusted = 0.1138)
- Alpha (annualized): **-6.08%** (daily = -0.000241, t = -0.11, p = 0.9142)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +0.3126 | +1.37 | 0.1719  |
| SMB | +0.5371 | +1.29 | 0.1965  |
| HML | -1.0908 | -2.82 | 0.0051 ** |
| RMW | -1.1815 | -2.76 | 0.0062 ** |
| CMA | +0.8343 | +1.71 | 0.0880  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### GRRR

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.1493 (adjusted = 0.1363)
- Alpha (annualized): **+105.85%** (daily = +0.004200, t = +0.99, p = 0.3213)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.2686 | +2.94 | 0.0035 ** |
| SMB | -0.0553 | -0.07 | 0.9439  |
| HML | -1.0831 | -1.48 | 0.1392  |
| RMW | -2.8401 | -3.51 | 0.0005 *** |
| CMA | +1.7518 | +1.90 | 0.0582  |

_Interpretation: Growth tilt; Weak profitability; Conservative investment; Modest factor fit_

### HTZ

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.0989 (adjusted = 0.0851)
- Alpha (annualized): **+37.19%** (daily = +0.001476, t = +0.43, p = 0.6660)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.0202 | +2.93 | 0.0037 ** |
| SMB | +2.2777 | +3.60 | 0.0004 *** |
| HML | +0.7774 | +1.32 | 0.1885  |
| RMW | +0.1892 | +0.29 | 0.7726  |
| CMA | +0.0958 | +0.13 | 0.8977  |

_Interpretation: Small-cap tilt; Value tilt; Modest factor fit_

### IREN

- Period: `2024-12-02` to `2026-03-31` (332 obs)
- R² = 0.3162 (adjusted = 0.3057)
- Alpha (annualized): **+100.91%** (daily = +0.004004, t = +1.38, p = 0.1686)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.4881 | +5.02 | 0.0000 *** |
| SMB | +0.2162 | +0.40 | 0.6883  |
| HML | -0.8434 | -1.68 | 0.0935  |
| RMW | -2.9520 | -5.31 | 0.0000 *** |
| CMA | -0.7259 | -1.15 | 0.2518  |

_Interpretation: Growth tilt; Weak profitability; Aggressive investment_

---
### Methodology

- **Orthodox FF5**: 2y daily OLS on Fama-French 5 factors (Mkt-RF, SMB, HML, RMW, CMA). Excess return = R_i - RF.
- **Mania Index**: 1y daily 6-factor OLS adding Carhart UMD. Three instability metrics quantile-ranked within this subreddit pool: (1-R²), |UMD beta|, mean BSE of 5 factor betas. Each 0~33.33 pts → total 0~100.
- Factor data: Kenneth R. French Data Library. Price data: Yahoo Finance via yfinance.

### Disclaimer

_Research and educational use only. Not investment advice. Past performance does not predict future returns._