# METH-372: Ask the same agent again before adding a team

## Summary

Subagents and teams cost more, and they still can't know rules you never wrote down. Fix: when an answer misses, reply in the same session with the missing rule. Use extra agents mainly to check work (review, tests). Why: field data from 463 developers and 45,471 work chunks (69% of sessions in Claude Code). Handing work to another agent cut "it's broken" replies by about 20%, but the developer's corrections did not drop. Asking a single agent a second time solved 3.9 points more tasks than one handed-off attempt. A team cost 2–6× more and saved about one failure report per 54 tasks. Preprint, field data (shows a link, not cause and effect). Tomorrow: before you start a subagent or a team, send one follow-up that adds the missing rule.

## Details

Reported Dec 15 (running many agents). Related: METH-221 (when parallel subagents really help in code).

## Sources

- [Ask again before adding a team (arXiv 2612.09314)](https://arxiv.org/abs/2612.09314)
