# EVAL-065: Eval: related-doc lookup

## Summary

Under a day (Dec 11). Pick 20 docs that share a customer, ticket or tag with other docs. For each one, ask for related docs two ways: by vector similarity, and by matching shared fields. Count how often a truly related doc shows up in the top 5. If shared fields win, add them to your ranking.

## Details

This was the eval to try on the morning of Dec 11. A later version the same day replaced it with the MemCtrl memory-control check (EVAL-066). Both are kept. A drafted run-to-run stability eval was swapped out because Nov 25 already covered repeating the same questions across runs. Goes with PIPE-057.

## Sources

- [PIPE-057: indexing — index relationships, not just text (shared fields for related docs)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-057.md)
- [EVAL-066: MemCtrl memory-control check](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-066.md)
