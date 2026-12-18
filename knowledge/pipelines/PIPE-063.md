# PIPE-063: Pipeline: ingestion and connectors — rewrite "my", "you" and "we" into explicit owners

## Summary

The ingestion angle (Dec 17): before extracting facts, rewrite "my", "you" and "we" into explicit owners, like "Kira's mom". Keep the speaker ID, source and time on every message. It's cheap at ingest time and very hard to fix later.

## Details

This goes with METH-383 ("My Mom Is Not Your Mom": memory mixes up people). This differs from earlier ingestion angles (PIPE-008, PIPE-017, PIPE-023, PIPE-035, PIPE-044, PIPE-054), which were about connectors, trust tiers, event-driven ingestion, repeatable syncs, source IDs on derived items, and starting the change feed before the backfill.

## Sources

- ["My Mom Is Not Your Mom" paper (arXiv)](https://arxiv.org/abs/2612.25673)
