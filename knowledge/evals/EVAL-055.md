# EVAL-055: Eval: changed-fact test

## Summary

About half a day (Dec 2). Find 20 facts in your data that changed over time (old → new value). Ask each one twice: "what is it now?" and "what was it on \<old date>?" Score % current-correct and % stale answers (old value given as current). A high stale rate means your enrichment overwrites or duplicates facts.

## Details

What it catches: an enrichment layer that overwrites a fact or stores two current values, then gives the old value as if it were still current.

Complements the enrichment practice in PIPE-047. Related: EVAL-045 checks whether enrichment fields agree across two runs, not whether a changed fact stays dated.

## Sources

- [PIPE-047: enrichment — facts get dates, not overwrites](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-047.md)
- [EVAL-045: enrichment stability test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-045.md)
