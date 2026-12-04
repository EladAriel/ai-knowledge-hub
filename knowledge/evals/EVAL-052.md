# EVAL-052: Eval: connector coverage check

## Summary

A half-day eval (Nov 29). For each source, such as a Drive folder, Jira project or Slack channel, compare the item count in the source with the item count in your index, split by space and permission group. Report coverage percentage and list the biggest gaps. Silent connector failures show up here first.

## Details

What it catches: a connector that quietly stops ingesting a space or a permission group, while the rest of the index looks healthy.

Complements the derived-lineage practice in PIPE-044. Related: EVAL-044 checks that a repeat sync doesn't churn the index; this eval checks that the index still covers the source.

## Sources

- [PIPE-044: ingestion and connectors — derived items keep their source IDs, and a change re-derives them in the same sync](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-044.md)
- [EVAL-044: re-sync churn test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-044.md)
