# PIPE-062: Pipeline: end-to-end — "forget" must work everywhere

## Summary

The end-to-end angle (Dec 16): a delete request has to clear the vector store, the raw graph storage and derived summaries, not just the record that states the fact. Check it by trying to rebuild the fact from what's left, not just by searching for it.

## Details

Why: Uproot (AAAI-27) found that deleting by search ranking destroyed a record that should have been kept in about 1 of 4 requests. On the 2 graph databases it tested, the built-in delete left the data in storage. Sources: Uproot paper (arXiv 2612.21492); Uproot code (github.com/SalmanAlfarisi5/uproot-aaai27, MIT).

This differs from earlier end-to-end angles (PIPE-007, PIPE-016, PIPE-026, PIPE-034, PIPE-043, PIPE-053), which were about the connector flow, routing, a compiled wiki, gate-then-score tests, routing by data type, or building one thin slice first. The related delete path on derived items is on PIPE-048 (indexing). The forget, then probe eval is EVAL-071.

## Sources

- [Uproot paper (arXiv)](https://arxiv.org/abs/2612.21492)
- [Uproot code (MIT)](https://github.com/SalmanAlfarisi5/uproot-aaai27)
