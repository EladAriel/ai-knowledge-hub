# PIPE-054: Pipeline: ingestion and connectors — start the change feed before the backfill

## Summary

The ingestion angle, from the Dec 8 evening source note: start listening for changes (a cursor or webhooks) before the multi-day history import begins, so edits made during the import aren't lost. Import the newest items first, so the brain is useful early. Source: a system-design write-up. It's one blog's opinion, not a benchmark.

## Details

This differs from earlier ingestion angles (PIPE-008, PIPE-017, PIPE-023, PIPE-035, PIPE-044). PIPE-023 already said to use events, not polling, and to keep separate queues for live uploads and bulk syncs so a big backfill can't stall urgent work. The added rule is timing: start the change feed before the history import, and import the newest items first.

The mid-backfill change test is EVAL-062.

## Sources

- [Start the change feed before the backfill (Dec 8)](https://roundz.ai/blog/system-design-enterprise-rag-assistant)
