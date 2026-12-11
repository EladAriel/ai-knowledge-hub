# METH-306: Syllo-Eval: score your agent from traces you already log

## Summary

Most eval tools make you add new tracing code, and they rarely show why a score came out as it did. The fix: pull traces from Phoenix (or JSON exports), turn them into standard steps (retrieval, plan, answer), and score them offline. Every score links back to the trace part it came from. A "repeat" mode re-scores old traces with a new rubric without calling the agent again. Authors include Intesa Sanpaolo. On EnterpriseRAG-Bench, its relevance judge accepted about 95% of gold docs, and answer scores matched human grades on a 30-question subset. It also maps 93 eval frameworks by the constraints a team has. Why it matters: change a rubric, re-score last month's traffic at no agent cost. Next: export 50 traces and run an import evaluation. Code is MIT, Python 3.12 + Postgres, 6 stars (early). Who adopts: devs.

## Details

Reported Dec 7 (feedback & monitoring). The Dec 6 methods digest listed Syllo-Eval as a term on METH-302; the full writeup is on this row. The repo stays a source here rather than a TOOL row (early, 6 stars). See also PIPE-052 (version tags on traces make this re-score useful).

## Sources

- [Syllo-Eval](https://arxiv.org/abs/2612.05459)
- [syllo-eval repo](https://github.com/SylloTips/syllo-eval)
