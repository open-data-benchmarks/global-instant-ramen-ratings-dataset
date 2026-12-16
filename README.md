# Global Instant Ramen Brands, Styles & Star Ratings Dataset

> Thousands of instant ramen noodle reviews across countries, brands, varieties, and 0–5 star ratings — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-2,580-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`2,580` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-instant-ramen-ratings-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `ramen-ratings.parquet` | 2,580 | 0.04 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-instant-ramen-ratings-da |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `ramen-ratings.parquet` | 2,580 | 0.04 MB | Review #, Brand, Variety, Style, Country |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-instant-ramen-ratings-dataset/releases/download/v2026.12/ramen-ratings.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("ramen-ratings.parquet")
```

## Schema Preview (`ramen-ratings.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Review #` | `VARCHAR` |
| `Brand` | `VARCHAR` |
| `Variety` | `VARCHAR` |
| `Style` | `VARCHAR` |
| `Country` | `VARCHAR` |
| `Stars` | `VARCHAR` |
| `Top Ten` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-ramen-d&utm_source=github&utm_medium=dataset&utm_campaign=global-instant-ramen-ratings-dataset) for structured `ecommerce` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset residentmario/ramen-ratings and original public platform records) and enriched with reproducible refresh tooling._
