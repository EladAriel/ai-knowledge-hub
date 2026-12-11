# EVAL-062: Eval: mid-backfill change test

## Summary

Half a day. Pick one source, such as a Drive folder, and start a full backfill. While it runs, edit 10 files, delete 5, and add 5. When it finishes, ask one question about each change and count how many the brain gets right. Any miss means a gap between the backfill and the live feed.

## Details

This is the eval to try from the Dec 8 evening ingestion notes. The matching pipeline practice is PIPE-054 (start the change feed before the backfill). It is not EVAL-044 (re-sync churn) or EVAL-056 (deleted-doc tombstone): the test changes files while the backfill is still running.

## Sources

- [PIPE-054: ingestion and connectors — start the change feed before the backfill](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-054.md)
