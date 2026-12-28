# cryptom-archive

Cryptom's public daily archive. Every table is gzip JSONL, one row a line. The newest weeks are one file a UTC day, at `cryptom-archive/<table>/<YYYY>/<YYYY-MM-DD>.jsonl.gz`. A month that closed more than 35 days ago, and is whole (or older than the table's earliest gap), is one file at `cryptom-archive/<table>/<YYYY>/<YYYY-MM>.jsonl.gz`. In index.json each of its days names the month (`in`) and its lines (`at`, `rows`), and `bundles` gives each month file's size and sha256. A correction to a rolled day is written as a day file and folded back into the month on the next run. So the file count grows by one per table per month, and a reader fetches at most a month to show a day. It holds market data and anonymous aggregates only, never a user's data.

| table | one row is | made by |
|---|---|---|
| `market_daily` | one coin's UTC day: open, high, low, close, volume, quote volume, return, realized volatility (hourly log returns × √24), and the hours seen (24 is a full day). A coin with no bars that day (not listed yet) has no row. | replay from Binance's public 1h klines (`cmd/archivebackfill`, generator `market-daily`) |
| `intel_events` | one news-intel window: the LLM sensor's sentiment, fear, euphoria, uncertainty, entropy, events and narratives. Replayed rows add `available_at` and `sensor_version`. | live: the deploy box (`cmd/archivepull`); replay: the same sensor over the news archive (generator `intel-replay`) |
| `signals` | one coin's UTC day of the kernel's signals **as it ran**: minutes the default strategy said buy / sell, its transitions, how often each signal flipped, the signal map at the day's last bar. Write-once: what was decided at the time is never replaced. | live: the deploy box (`cmd/core` signal_live.go → cryptom-api → `cmd/archivepull`) |
| `signals_replay` | the same row, from the kernel's own code replayed over 1m bars at a pinned version: what it would have decided. Bar-driven signals only; `excluded` names the families a replay cannot reproduce (news sentiment, funding, fear-greed, correlation). | replay (`core signal-replay` via `cmd/archivebackfill`, generator `signals-replay`) |
| `portfolio_daily` | one aggregate row a day across all accounts: counts, mean concentration and entropy, the optimizer mix. No account ids and no dollar amounts; the means are left out when fewer than five accounts were active. | live only |

## index.json

`{"format": 2, "tables": {"<table>": {"<day>": {"source", "generator", "version", "rows", "bytes", "sha256"}}}}`. A day missing from the index is not archived yet. A day with `rows: 0` was computed and held nothing (no bars, no news).

## One record, one method

The archive is filled backwards from yesterday, in small idle-time batches: to 2024-01-01 first, to 2020 later. Some periods are missing until the sweep reaches them. A **replay** (recomputed from history by a versioned generator) replaces a **live** day and any older replay version. A live day never replaces a replay. So every day ends up made the same way, and a newer generator version sweeps the archive again. The one exception is `signals`: a record of decisions, kept beside `signals_replay` and never replaced.

**Stateful replays** (`signals_replay`) need history behind each day. The kernel's longest lookback is 200 days of 1m bars, so each batch is warmed up on the 210 days before it. After its own days it carries its state forward into the newer days already archived, which were computed with a later start. It rewrites each one that differs and stops at the first that matches byte for byte (converged). `warm_from` in the index is the first day of the run that produced or confirmed a day. At the same version, an earlier `warm_from` wins. So the sweep runs newest first and still leaves every day as if computed from the start of history.

Budgets, checked before any write: 300 MB, 20,000 files, 20 MB a file.
