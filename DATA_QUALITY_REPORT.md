# CSE Dataset - Data Quality Report

Generated: 2026-12-05T02:27:07Z

## Summary

| Metric | Value |
|---|---|
| Total rows | 1,279,713 |
| Symbols | 307 |
| Date range | 2010-01-01 to 2026-12-04 |
| Columns | 46 |
| Duplicate `(symbol, date)` rows | 0 |
| OHLC-invalid rows | 0 (0.00%) |
| Source OHLC-invalid rows | 41,768 |
| OHLC-repaired rows | 41,768 |
| `volume_zscore` null rate | 0.00% |
| Adjusted-close rows | 0 |
| Adjusted-close symbols | 0 |
| Dividend rows with amount | 0 / 1,784 |
| Interest-rate source rows | 0 / 0 |
| Interest-rate max date | n/a |
| Interest-rate staleness | n/a days |
| Rows with T-bill 3M | 0 |
| Rows with policy rate | 0 |
| Rows with symbol sentiment | 0 |
| Symbols with sentiment | 0 |
| Rows with macro data (sp500 non-null) | 1,224,398 |
| Rows with market sentiment | 176,027 |
| Max-date staleness | 1 days |

## Validation Gates

- PASS: all configured quality gates passed

## Null Values by Column

| Column | Null Count | Null % |
|---|---|---|
| `policy_rate` | 1,279,713 | 100.0% |
| `vader_score_mean` | 1,279,713 | 100.0% |
| `vader_score_max` | 1,279,713 | 100.0% |
| `vader_label` | 1,279,713 | 100.0% |
| `finbert_label` | 1,279,713 | 100.0% |
| `tbill_6m` | 1,279,713 | 100.0% |
| `tbill_3m` | 1,279,713 | 100.0% |
| `tbill_12m` | 1,279,713 | 100.0% |
| `market_vader_mean` | 1,103,686 | 86.24% |
| `market_news_count` | 1,103,686 | 86.24% |
| `gdp_growth_pct` | 55,315 | 4.32% |
| `sp500` | 55,315 | 4.32% |
| `usd_lkr` | 55,315 | 4.32% |
| `nikkei225` | 55,315 | 4.32% |
| `inflation_pct` | 55,315 | 4.32% |
| `hangseng` | 55,315 | 4.32% |
| `close_to_ma200` | 29,357 | 2.29% |
| `close_to_ma50` | 7,162 | 0.56% |
| `return_20d` | 5,978 | 0.47% |
| `volatility_20d` | 3,018 | 0.24% |
| `return_5d` | 1,529 | 0.12% |
| `pct_change_1d` | 464 | 0.04% |
| `return_1d` | 464 | 0.04% |

## Symbols with Thin Coverage (< 250 trading days)

| Symbol | First Date | Last Date | Trading Days |
|---|---|---|---|
| AAF.R0000 | 2026-08-14 | 2026-08-21 | 6 |
| CARE.R0000 | 2026-12-02 | 2026-12-04 | 3 |
| CHL.N0000 | 2026-03-02 | 2026-12-04 | 200 |
| CHL.X0000 | 2026-03-02 | 2026-12-04 | 194 |
| CINS.N0000 | 2026-03-02 | 2026-12-03 | 162 |
| CPRT.R0000 | 2026-10-19 | 2026-10-26 | 6 |
| CRL.R0000 | 2026-11-30 | 2026-12-04 | 5 |
| HNBF.R0000 | 2026-06-10 | 2026-06-18 | 7 |
| HNBF.R0001 | 2026-06-10 | 2026-06-18 | 7 |
| JXG.N0000 | 2026-03-02 | 2026-12-04 | 200 |
| MBSL.R0001 | 2026-07-21 | 2026-07-29 | 7 |
| NAMU.N0000 | 2026-03-02 | 2026-12-04 | 198 |
| NTB.R0000 | 2026-12-02 | 2026-12-04 | 3 |
| NTB.R0001 | 2026-12-02 | 2026-12-04 | 3 |
| SFIN.R0000 | 2026-10-30 | 2026-11-06 | 6 |
| SING.N0000 | 2026-07-23 | 2026-12-04 | 94 |
| TAJ.R0000 | 2026-11-16 | 2026-11-20 | 5 |

## Known Limitations

- `usd_lkr` is annual World Bank data forward-filled to daily rows.
- `interest_rates.csv` is populated from a manual CBSL CSV/XLSX import under `data/raw/macro/`.
- `adj_close` applies only dividend rows with parsed `amount_per_share`; missing amounts are reported.
- `vader_label` is derived from VADER thresholds; true `finbert_label` is reserved for model inference.
- Symbol-level sentiment is partial and depends on dated CSE announcement records.
- `source_*` OHLC columns preserve original CSE values where high/low repairs were needed.
