# METH-374: Subtext (Tencent): a knowledge layer for data agents

## Summary

Warehouse tables don't explain their business meaning, so agents pick the wrong table or metric. Solution: short notes in 4 layers: table info, column info, value profiles and lineage. They're built from real SQL that people ran, and refreshed only when something changes. The rule is to keep only what helps the agent decide. Numbers: average relative accuracy went up 61% on WeSQL and 52% on Spider 2.0 Lite. It has been in production for 18 months and covers 8.7M tables. Limit: no released code was found. Why it matters: it's a clear pattern for "chat with your data" systems: build the meaning layer from query logs. Next: take 20 real SQL queries and have an LLM write notes for each table and column they use. Who adopts: architects and product.

## Details

Reported Dec 16 (end-to-end).

## Sources

- [Subtext paper (arXiv)](https://arxiv.org/abs/2612.21432)
