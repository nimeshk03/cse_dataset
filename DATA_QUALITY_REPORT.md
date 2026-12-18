# CSE Dataset - Data Quality Report

Generated: 2026-12-18T23:33:24Z

## Summary

| Metric | Value |
|---|---|
| Total rows | 1,282,391 |
| Symbols | 311 |
| Date range | 2010-01-01 to 2026-12-18 |
| Columns | 46 |
| Duplicate `(symbol, date)` rows | 0 |
| OHLC-invalid rows | 0 (0.00%) |
| Source OHLC-invalid rows | 42,878 |
| OHLC-repaired rows | 42,878 |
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
| Rows with market sentiment | 176,385 |
| Max-date staleness | 0 days |

## Validation Gates

- PASS: all configured quality gates passed

## Null Values by Column

| Column | Null Count | Null % |
|---|---|---|
| `policy_rate` | 1,282,391 | 100.0% |
| `vader_score_mean` | 1,282,391 | 100.0% |
| `vader_score_max` | 1,282,391 | 100.0% |
| `vader_label` | 1,282,391 | 100.0% |
| `finbert_label` | 1,282,391 | 100.0% |
| `tbill_6m` | 1,282,391 | 100.0% |
| `tbill_3m` | 1,282,391 | 100.0% |
| `tbill_12m` | 1,282,391 | 100.0% |
| `market_vader_mean` | 1,106,006 | 86.25% |
| `market_news_count` | 1,106,006 | 86.25% |
| `gdp_growth_pct` | 57,993 | 4.52% |
| `sp500` | 57,993 | 4.52% |
| `usd_lkr` | 57,993 | 4.52% |
| `nikkei225` | 57,993 | 4.52% |
| `inflation_pct` | 57,993 | 4.52% |
| `hangseng` | 57,993 | 4.52% |
| `close_to_ma200` | 29,381 | 2.29% |
| `close_to_ma50` | 7,181 | 0.56% |
| `return_20d` | 5,997 | 0.47% |
| `volatility_20d` | 3,037 | 0.24% |
| `return_5d` | 1,543 | 0.12% |
| `pct_change_1d` | 1,166 | 0.09% |
| `return_1d` | 1,166 | 0.09% |

## Symbols with Thin Coverage (< 250 trading days)

| Symbol | First Date | Last Date | Trading Days |
|---|---|---|---|
| AAF.R0000 | 2026-08-14 | 2026-08-21 | 6 |
| BERU.R0000 | 2026-12-18 | 2026-12-18 | 1 |
| CARE.R0000 | 2026-12-02 | 2026-12-09 | 6 |
| CHL.N0000 | 2026-03-02 | 2026-12-18 | 210 |
| CHL.X0000 | 2026-03-02 | 2026-12-18 | 202 |
| CINS.N0000 | 2026-03-02 | 2026-12-18 | 169 |
| CPRT.R0000 | 2026-10-19 | 2026-10-26 | 6 |
| CRL.R0000 | 2026-11-30 | 2026-12-08 | 7 |
| HNBF.R0000 | 2026-06-10 | 2026-06-18 | 7 |
| HNBF.R0001 | 2026-06-10 | 2026-06-18 | 7 |
| JXG.N0000 | 2026-03-02 | 2026-12-18 | 209 |
| LWL.R0000 | 2026-12-18 | 2026-12-18 | 1 |
| MBSL.R0001 | 2026-07-21 | 2026-07-29 | 7 |
| NAMU.N0000 | 2026-03-02 | 2026-12-18 | 208 |
| NTB.R0000 | 2026-12-02 | 2026-12-09 | 6 |
| NTB.R0001 | 2026-12-02 | 2026-12-09 | 6 |
| SFIN.R0000 | 2026-10-30 | 2026-11-06 | 6 |
| SING.N0000 | 2026-07-23 | 2026-12-18 | 104 |
| TAJ.R0000 | 2026-11-16 | 2026-11-20 | 5 |
| UBC.R0000 | 2026-12-18 | 2026-12-18 | 1 |
| WAPO.R0000 | 2026-12-07 | 2026-12-11 | 5 |

## Known Limitations

- `usd_lkr` is annual World Bank data forward-filled to daily rows.
- `interest_rates.csv` is populated from a manual CBSL CSV/XLSX import under `data/raw/macro/`.
- `adj_close` applies only dividend rows with parsed `amount_per_share`; missing amounts are reported.
- `vader_label` is derived from VADER thresholds; true `finbert_label` is reserved for model inference.
- Symbol-level sentiment is partial and depends on dated CSE announcement records.
- `source_*` OHLC columns preserve original CSE values where high/low repairs were needed.
