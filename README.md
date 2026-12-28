# cryptom-archive

Cryptom's public daily archive. Every table is one gzip JSONL file per UTC day, at `cryptom-archive/<table>/<YYYY>/<YYYY-MM-DD>.jsonl.gz`. It holds market data and anonymous aggregates only, never a user's data.

| table | one row is | made by |
|---|---|---|
| `market_daily` | one coin's UTC day: open, high, low, close, volume, quote volume, return, realized volatility (hourly log returns × √24), and the hours seen (24 is a full day). A coin with no bars that day (not listed yet) has no row. | replay from Binance's public 1h klines (`cmd/archivebackfill`, generator `market-daily`) |
| `intel_events` | one news-intel window: the LLM sensor's sentiment, fear, euphoria, uncertainty, entropy, events and narratives. Replayed rows add `available_at` and `sensor_version`. | live: the deploy box (`cmd/archivepull`); replay: the same sensor over the news archive (generator `intel-replay`) |
| `portfolio_daily` | one aggregate row a day across all accounts: counts, mean concentration and entropy, the optimizer mix. No account ids and no dollar amounts; the means are left out when fewer than five accounts were active. | live only |

## index.json

`{"format": 2, "tables": {"<table>": {"<day>": {"source", "generator", "version", "rows", "bytes", "sha256"}}}}`. A day missing from the index is not archived yet. A day with `rows: 0` was computed and held nothing (no bars, no news).

## One record, one method

The archive is filled backwards from yesterday, in small idle-time batches: to 2024-01-01 first, to 2020 later. Some periods are missing until the sweep reaches them. A **replay** (recomputed from history by a versioned generator) replaces a **live** day and any older replay version. A live day never replaces a replay. So every day ends up made the same way, and a newer generator version sweeps the archive again.

Budgets, checked before any write: 300 MB, 20,000 files, 20 MB a file.
