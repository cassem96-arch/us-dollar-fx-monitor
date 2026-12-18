# U.S. Dollar Index & Major FX Rates Monitor

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Monitors the Federal Reserve Broad Trade-Weighted U.S. Dollar Index alongside five major spot exchange rates (EUR, JPY, CNY, GBP, CAD) for trend shifts, currency drawdowns, and unusual daily FX swings.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `daily` calendar, truncates to the common end date (`2026-12-11`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `20`- and `50`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-02 to 2026-12-11)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **738 trading days** analyzed (`2024-01-02` to `2026-12-11`), with **0** missing values remaining after cleaning.
- **Broad U.S. Dollar Index (`DTWEXBGS`)**: latest **125.16** (+5.69% vs end-2023), currently in **Uptrend**.
- **Period range for Broad U.S. Dollar Index**: low of **117.44** (2026-01-29) to high of **130.04** (2025-01-13).
- **Unusual-move alerts**: **51** flagged for `DTWEXBGS` (|change| > 2x prior 20-period std dev).
- **USD per EUR (`DEXUSEU`)**: latest **1.08** (-2.46% since end-2023).
- **JPY per USD (`DEXJPUS`)**: latest **161.33** (+14.48% since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `DTWEXBGS` | Broad U.S. Dollar Index | Daily, index Jan 2006=100 | [DTWEXBGS](https://fred.stlouisfed.org/series/DTWEXBGS) | 2026-12-18 04:45 CT | 2006-01-02 to 2026-12-11 |
| `DEXUSEU` | USD per EUR | Daily, U.S. dollars to 1 Euro | [DEXUSEU](https://fred.stlouisfed.org/series/DEXUSEU) | 2026-12-18 04:45 CT | 1999-01-04 to 2026-12-11 |
| `DEXJPUS` | JPY per USD | Daily, Japanese Yen to 1 USD | [DEXJPUS](https://fred.stlouisfed.org/series/DEXJPUS) | 2026-12-18 04:45 CT | 1971-01-04 to 2026-12-11 |
| `DEXCHUS` | CNY per USD | Daily, Chinese Yuan to 1 USD | [DEXCHUS](https://fred.stlouisfed.org/series/DEXCHUS) | 2026-12-18 04:45 CT | 1981-01-02 to 2026-12-11 |
| `DEXUSUK` | USD per GBP | Daily, U.S. dollars to 1 Pound | [DEXUSUK](https://fred.stlouisfed.org/series/DEXUSUK) | 2026-12-18 04:45 CT | 1971-01-04 to 2026-12-11 |
| `DEXCAUS` | CAD per USD | Daily, Canadian Dollars to 1 USD | [DEXCAUS](https://fred.stlouisfed.org/series/DEXCAUS) | 2026-12-18 04:45 CT | 1971-01-04 to 2026-12-11 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `Broad USD Index` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
