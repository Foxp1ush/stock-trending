# Weekly Report — `wallstreetbets` — 2026-W51

Generated: 2026-12-14  ·  Source: `apewisdom:wallstreetbets`  ·  Lookback: 7 days

[← Back to dashboard](2026-W51.md)

## Part 1 — Orthodox FF5 Regression

Successful regressions: **10 / 10**

| Ticker | Alpha (ann %) | Mkt-RF β | SMB β | HML β | RMW β | CMA β | R² | N | Comment |
|--------|---------------|----------|-------|-------|-------|-------|------|------|---------|
| NVDA | +27.50% | +1.555 | -0.837 | -1.389 | -0.284 | +1.206 | 0.679 | 323 | Large-cap tilt; Growth tilt; Conservative investment |
| MU | +97.57% | +1.972 | -0.413 | -0.122 | -1.013 | +0.146 | 0.406 | 323 | Weak profitability; Significant positive alpha |
| AVGO | +66.26% | +1.545 | -0.112 | -1.472 | +0.094 | -0.106 | 0.461 | 323 | Growth tilt |
| TSLA | -5.46% | +2.124 | -0.137 | -0.107 | -0.379 | -0.691 | 0.500 | 323 | Aggressive investment |
| GOOG | +38.63% | +0.994 | +0.138 | -0.538 | +0.394 | -0.601 | 0.465 | 323 | Growth tilt; Aggressive investment |
| AMD | +32.32% | +1.580 | -0.585 | -0.467 | -1.711 | -0.278 | 0.492 | 323 | Large-cap tilt; Weak profitability |
| GOOGL | +39.90% | +1.003 | +0.133 | -0.548 | +0.416 | -0.615 | 0.460 | 323 | Growth tilt; Aggressive investment |
| DTE | +4.45% | +0.342 | -0.221 | +0.575 | -0.194 | +0.062 | 0.165 | 323 | Value tilt; Modest factor fit |
| MSTR | -76.99% | +1.628 | +0.533 | -0.532 | -2.227 | -0.200 | 0.392 | 323 | Small-cap tilt; Growth tilt; Weak profitability |
| ET | -6.75% | +0.753 | -0.294 | +0.349 | -0.366 | +0.481 | 0.344 | 323 | Neutral profile |

## Part 2 — Mania Index (within-subreddit ranking)

Quantile rank within this subreddit's pool (0~100). Higher score = more mania-like (poor factor fit, strong momentum, unstable betas).

| Ticker | **Mania** | invR² pt | UMD pt | BSE pt | R² | UMD β | mean_bse | idio_vol | N |
|--------|-----------|----------|--------|--------|------|-------|----------|----------|---|
| MU | **90.00** | 26.67 | 33.33 | 30.00 | 0.354 | +1.223 | 1.1128 | 0.0367 | 73 |
| AMD | **63.33** | 6.67 | 30.00 | 26.67 | 0.602 | +1.075 | 0.7409 | 0.0244 | 73 |
| MSTR | **60.00** | 23.33 | 3.33 | 33.33 | 0.423 | -0.867 | 1.2844 | 0.0424 | 73 |
| DTE | **53.33** | 33.33 | 13.33 | 6.67 | 0.065 | -0.007 | 0.3026 | 0.0100 | 73 |
| TSLA | **53.33** | 20.00 | 10.00 | 23.33 | 0.468 | -0.012 | 0.5145 | 0.0170 | 73 |
| AVGO | **53.33** | 10.00 | 23.33 | 20.00 | 0.598 | +0.411 | 0.4810 | 0.0159 | 73 |
| NVDA | **46.67** | 3.33 | 26.67 | 16.67 | 0.719 | +0.632 | 0.3674 | 0.0121 | 73 |
| GOOGL | **46.67** | 16.67 | 16.67 | 13.33 | 0.500 | +0.132 | 0.3392 | 0.0112 | 73 |
| GOOG | **43.33** | 13.33 | 20.00 | 10.00 | 0.514 | +0.147 | 0.3267 | 0.0108 | 73 |
| ET | **40.00** | 30.00 | 6.67 | 3.33 | 0.164 | -0.054 | 0.2874 | 0.0095 | 73 |

## Per-ticker FF5 Detail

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

### MU

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.4061 (adjusted = 0.3967)
- Alpha (annualized): **+97.57%** (daily = +0.003872, t = +2.14, p = 0.0333)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.9718 | +10.81 | 0.0000 *** |
| SMB | -0.4132 | -1.23 | 0.2203  |
| HML | -0.1222 | -0.39 | 0.6952  |
| RMW | -1.0126 | -2.90 | 0.0040 ** |
| CMA | +0.1456 | +0.37 | 0.7110  |

_Interpretation: Weak profitability; Significant positive alpha_

### AVGO

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.4609 (adjusted = 0.4524)
- Alpha (annualized): **+66.26%** (daily = +0.002630, t = +1.79, p = 0.0739)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.5445 | +10.45 | 0.0000 *** |
| SMB | -0.1122 | -0.41 | 0.6807  |
| HML | -1.4716 | -5.83 | 0.0000 *** |
| RMW | +0.0936 | +0.33 | 0.7409  |
| CMA | -0.1063 | -0.33 | 0.7383  |

_Interpretation: Growth tilt_

### TSLA

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.5002 (adjusted = 0.4923)
- Alpha (annualized): **-5.46%** (daily = -0.000217, t = -0.14, p = 0.8857)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +2.1236 | +13.99 | 0.0000 *** |
| SMB | -0.1366 | -0.49 | 0.6258  |
| HML | -0.1066 | -0.41 | 0.6813  |
| RMW | -0.3794 | -1.31 | 0.1925  |
| CMA | -0.6907 | -2.11 | 0.0353 * |

_Interpretation: Aggressive investment_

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

### GOOGL

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.4595 (adjusted = 0.4510)
- Alpha (annualized): **+39.90%** (daily = +0.001583, t = +1.94, p = 0.0531)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.0034 | +12.21 | 0.0000 *** |
| SMB | +0.1327 | +0.88 | 0.3816  |
| HML | -0.5476 | -3.90 | 0.0001 *** |
| RMW | +0.4164 | +2.65 | 0.0085 ** |
| CMA | -0.6152 | -3.48 | 0.0006 *** |

_Interpretation: Growth tilt; Aggressive investment_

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

### MSTR

- Period: `2024-12-13` to `2026-03-31` (323 obs)
- R² = 0.3919 (adjusted = 0.3823)
- Alpha (annualized): **-76.99%** (daily = -0.003055, t = -1.37, p = 0.1721)

Factor loadings:

| Factor | β | t-stat | p-value |
|--------|---|--------|---------|
| Mkt-RF | +1.6284 | +7.24 | 0.0000 *** |
| SMB | +0.5327 | +1.28 | 0.1998  |
| HML | -0.5320 | -1.38 | 0.1671  |
| RMW | -2.2273 | -5.17 | 0.0000 *** |
| CMA | -0.2000 | -0.41 | 0.6797  |

_Interpretation: Small-cap tilt; Growth tilt; Weak profitability_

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