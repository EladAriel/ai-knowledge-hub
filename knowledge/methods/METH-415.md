# METH-415: Fix harness bloat before blaming the model, and route bounded worker tasks to cheaper models

## Summary

Problem: running multiple agents multiplies token burn even when models score almost the same. Fix: audit your harness overhead first, then test putting a strong coordinator over fast, cheap workers for well-scoped tasks (keeping strong models on hard code edits). Why: running one model across 8 coding harnesses on 230 tasks, the top 6 scored within 1.3 points (56.9–58.2%) while token spend varied about 2.8x (17.4M–48.2M per task). Shifting about 90% of worker tokens to Flash models under a frontier coordinator cut cost 55–77% across 111 tasks (mean 0.688–0.689 vs 0.700; preprint, equivalence not proven). Tomorrow: keep your harness lean and route bounded read/search or routine worker tasks to a cheaper tier (e.g., Haiku/Flash) while keeping a strong model coordinating.

## Details

From a Dec 19 review on managing multiple agents. Related: METH-222 (Partial Routing) and EVAL-032 (same model across 7 harnesses).

Dec 30 update: a Dec 30 review on token efficiency, "MiniMax Code: same model, different token use depending on the harness", covered the same source. There, one model ran in 8 harnesses on 230 tasks; the top six harnesses scored within 1.31 percentage points, but token use per task among them differed by up to 2.3 times. On 111 tasks, a strong model managing Flash-tier workers cut cost by 55%–77% compared with a coordinator and workers that both use the strong model, while keeping high scores. Evidence: company report; MiniMax tested its own harness. The paper recommends leaving long, interdependent tasks with a single strong model. For a coding-agent harness: on tasks that can be split, let Claude Code or Codex plan, and pi or OpenRouter execute with a cheap model. The review proposes an A/B test on 20 tasks: a single strong model versus a strong model that plans and a cheap model that executes, comparing cost per merged PR.

## Source notes

### Dec 30 update: MiniMax Code, same model with different token use depending on the harness

- The same model was run in 8 harnesses on 230 tasks.
- The six highest-scoring harnesses were within 1.31 percentage points of one another, but their token consumption per task differed by as much as 2.3 times.
- Across 111 tasks, a strong model supervising Flash-tier workers reduced cost by 55%–77%, compared with a setup in which both the coordinator and the workers use the strong model, while maintaining high scores.
- Evidence: a company report. MiniMax tested its own harness.
- The paper advises leaving long, interdependent tasks to a single strong model.

### Recommendations for a coding-agent harness

- For tasks that can be divided, have Claude Code or Codex do the planning, and have pi or OpenRouter execute the work with a cheap model.

### Next steps

1. Add a breakdown to harness telemetry showing cache-write cost in dollars by cause: cold start, a change to the prefix, and a prefix that was cached but not read.
2. Run an A/B test on 20 tasks: a single strong model against a strong model that plans paired with a cheap model that executes. Compare the cost per merged PR.

## Sources

- [Harness overhead and cheap workers (arXiv 2612.13801)](https://arxiv.org/abs/2612.13801)
