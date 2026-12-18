# RESULTS: U.S. Dollar Index & Major FX Rates Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-02 to 2026-12-11** (738 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **856**
- Holiday / all-missing rows dropped: **37**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **0**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **738**

## Period summary (2024-01-02 to 2026-12-11)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Broad U.S. Dollar Index (`DTWEXBGS`) | 118.42 | 125.16 | +5.69% | 117.44 (2026-01-29) | 130.04 (2025-01-13) | 51 | Uptrend |
| USD per EUR (`DEXUSEU`) | 1.11 | 1.08 | -2.46% | 1.02 (2025-01-13) | 1.20 (2026-01-27) | 48 | Downtrend |
| JPY per USD (`DEXJPUS`) | 140.92 | 161.33 | +14.48% | 140.66 (2024-09-13) | 163.86 (2026-07-29) | 45 | Uptrend |
| CNY per USD (`DEXCHUS`) | 7.10 | 6.68 | -5.90% | 6.65 (2026-11-02) | 7.35 (2025-04-09) | 54 | Downtrend |
| USD per GBP (`DEXUSUK`) | 1.27 | 1.29 | +1.37% | 1.22 (2025-01-13) | 1.38 (2026-01-29) | 49 | Downtrend |
| CAD per USD (`DEXCAUS`) | 1.32 | 1.44 | +8.81% | 1.33 (2024-01-02) | 1.46 (2025-02-03) | 44 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Broad U.S. Dollar Index | 2024 | 251 | 118.42 | 129.28 | +9.17% | 20 | 13 | 7 |
| Broad U.S. Dollar Index | 2025 | 250 | 129.28 | 119.75 | -7.37% | 13 | 5 | 8 |
| Broad U.S. Dollar Index | 2026 | 237 | 119.75 | 125.16 | +4.52% | 18 | 9 | 9 |
| USD per EUR | 2024 | 251 | 1.11 | 1.04 | -6.43% | 16 | 5 | 11 |
| USD per EUR | 2025 | 250 | 1.04 | 1.17 | +13.38% | 15 | 10 | 5 |
| USD per EUR | 2026 | 237 | 1.17 | 1.08 | -8.06% | 17 | 7 | 10 |
| JPY per USD | 2024 | 251 | 140.92 | 157.37 | +11.67% | 18 | 9 | 9 |
| JPY per USD | 2025 | 250 | 157.37 | 156.80 | -0.36% | 16 | 11 | 5 |
| JPY per USD | 2026 | 237 | 156.80 | 161.33 | +2.89% | 11 | 3 | 8 |
| CNY per USD | 2024 | 251 | 7.10 | 7.30 | +2.81% | 17 | 8 | 9 |
| CNY per USD | 2025 | 250 | 7.30 | 6.99 | -4.19% | 20 | 7 | 13 |
| CNY per USD | 2026 | 237 | 6.99 | 6.68 | -4.47% | 17 | 6 | 11 |
| USD per GBP | 2024 | 251 | 1.27 | 1.25 | -1.74% | 15 | 4 | 11 |
| USD per GBP | 2025 | 250 | 1.25 | 1.34 | +7.40% | 18 | 10 | 8 |
| USD per GBP | 2026 | 237 | 1.34 | 1.29 | -3.93% | 16 | 8 | 8 |
| CAD per USD | 2024 | 251 | 1.32 | 1.44 | +9.07% | 13 | 10 | 3 |
| CAD per USD | 2025 | 250 | 1.44 | 1.37 | -4.78% | 14 | 4 | 10 |
| CAD per USD | 2026 | 237 | 1.37 | 1.44 | +4.76% | 17 | 8 | 9 |

## Regime analysis (Broad USD Index terciles)

Tercile cut points computed from `DTWEXBGS` over the analysis window: Low <= **120.5051**, Medium, High > **122.3548**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Broad U.S. Dollar Index | Low | 246 | 119.35 | -0.03% | +0.20% | 19 | 7.7% |
| Broad U.S. Dollar Index | Medium | 246 | 121.22 | +0.03% | +0.20% | 12 | 4.9% |
| Broad U.S. Dollar Index | High | 246 | 125.13 | +0.02% | +0.24% | 20 | 8.1% |
| USD per EUR | Low | 246 | 1.16 | +0.03% | +0.27% | 16 | 6.5% |
| USD per EUR | Medium | 246 | 1.12 | -0.03% | +0.28% | 13 | 5.3% |
| USD per EUR | High | 246 | 1.08 | -0.00% | +0.36% | 19 | 7.7% |
| JPY per USD | Low | 246 | 154.34 | -0.01% | +0.40% | 12 | 4.9% |
| JPY per USD | Medium | 246 | 152.35 | +0.09% | +0.37% | 12 | 4.9% |
| JPY per USD | High | 246 | 152.64 | -0.02% | +0.51% | 21 | 8.5% |
| CNY per USD | Low | 246 | 6.94 | -0.03% | +0.10% | 21 | 8.5% |
| CNY per USD | Medium | 246 | 7.06 | -0.01% | +0.09% | 15 | 6.1% |
| CNY per USD | High | 246 | 7.19 | +0.01% | +0.14% | 18 | 7.3% |
| USD per GBP | Low | 246 | 1.34 | +0.03% | +0.30% | 16 | 6.5% |
| USD per GBP | Medium | 246 | 1.31 | -0.02% | +0.30% | 18 | 7.3% |
| USD per GBP | High | 246 | 1.28 | -0.00% | +0.35% | 15 | 6.1% |
| CAD per USD | Low | 246 | 1.38 | -0.01% | +0.23% | 14 | 5.7% |
| CAD per USD | Medium | 246 | 1.38 | +0.02% | +0.22% | 16 | 6.5% |
| CAD per USD | High | 246 | 1.40 | +0.02% | +0.27% | 14 | 5.7% |
