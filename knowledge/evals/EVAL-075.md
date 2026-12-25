# EVAL-075: Eval: call-edge coverage

## Summary

Under a day (Dec 20). Pick 20 known function calls in one repo, where you know which function calls which. Ask your code index or code graph for the callers of each called function. Count the known callers it misses. This shows whether agents that rely on the graph will miss real code paths.

## Details

The Dec 20 eval to try (stage: indexing). It goes with METH-397 (SpannerCG). For filter selectivity, see the filtered recall audit (EVAL-018), which compares filtered search against an exact scan at different filter widths.

## Sources

- [METH-397: SpannerCG: one shared code graph for coding agents](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-397.md)
