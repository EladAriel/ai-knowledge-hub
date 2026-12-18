# PIPE-052: Pipeline: feedback & monitoring — tag every trace with versions

## Summary

The feedback-and-monitoring angle (Dec 7): add prompt, model, index, and retriever versions to each logged trace. Then any drop in quality can be split by "before vs after change," and old traces can be re-scored when your rubric changes.

## Details

This differs from earlier feedback-and-monitoring angles (PIPE-015, PIPE-025, PIPE-033, PIPE-042), which were about logging what the model saw, a trace-score-route-fix loop, mining content gaps, or a weekly thumbs-down review. PIPE-025 already said to version the embedding model, index, prompts and memory. The added rule is to put those versions on every logged trace, so a quality drop can be split before vs after a change, and last month's traffic can be re-scored when the rubric changes (see METH-306, Syllo-Eval). The re-ask signal check is EVAL-060.

Who owns it: Architects require version tags on the trace format. Devs add prompt, model, index, and retriever versions to each logged trace. Product reviews EVAL-060.

Dec 15 update: the feedback-and-monitoring angle is a new row, PIPE-061 (testing every change against the same fixed eval set quietly overfits it: draw fresh test questions each round, or accept a change only if it beats the current score by a clear margin).

## Sources

- [METH-306: Syllo-Eval: score your agent from traces you already log](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-306.md)
- [EVAL-060: re-ask signal check](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-060.md)
- [PIPE-061: feedback & monitoring — draw fresh test questions each round](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-061.md)
