# cryptom-archive

Cryptom's daily archive, written by `cryptom-gocore/cmd/archivepull`. The deploy box keeps only what the app serves. Each closed UTC day is pulled, checked, committed here, and only then deleted from the box.

- `cryptom-archive/intel_events/<YYYY>/<YYYY-MM-DD>.jsonl.gz`: the news-intel events of that day (market data, no user data).
- `cryptom-archive/portfolio_daily/<YYYY>/<YYYY-MM-DD>.jsonl.gz`: one aggregate row a day across all accounts: counts, mean concentration and entropy, the optimizer mix. No account ids and no dollar amounts; the means are left out when fewer than five accounts were active.
- `cryptom-archive/index.json`: the days present, per table.

Each file is gzip JSONL, written once. Budgets, checked before any write: 300 MB, 5,000 files, 20 MB a file.
