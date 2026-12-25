# METH-415: Fix harness bloat before blaming the model, and route bounded worker tasks to cheaper models

## Summary

Problem: running multiple agents multiplies token burn even when models score almost the same. Fix: audit your harness overhead first, then test putting a strong coordinator over fast, cheap workers for well-scoped tasks (keeping strong models on hard code edits). Why: running one model across 8 coding harnesses on 230 tasks, the top 6 scored within 1.3 points (56.9–58.2%) while token spend varied about 2.8x (17.4M–48.2M per task). Shifting about 90% of worker tokens to Flash models under a frontier coordinator cut cost 55–77% across 111 tasks (mean 0.688–0.689 vs 0.700; preprint, equivalence not proven). Tomorrow: keep your harness lean and route bounded read/search or routine worker tasks to a cheaper tier (e.g., Haiku/Flash) while keeping a strong model coordinating.

## Details

Reported Dec 19 (managing multiple agents). Related: METH-222 (Partial Routing) and EVAL-032 (same model across 7 harnesses).

## Sources

- [Harness overhead and cheap workers (arXiv 2612.13801)](https://arxiv.org/abs/2612.13801)
