# METH-446: SWELSP: add the symbol name to grep results so the agent fetches definitions through LSP

## Summary

What it is: `src/foo.py:42` becomes `src/foo.py:42::method1`, and the agent fetches the definition through LSP instead of reading code windows. Why it saves: API cost fell by 10.1%–21.3% on SWE-bench Multilingual, and Pass@1 held or improved on all three models. On GPT-5.5 the cost per solved issue fell from $0.733 to $0.650. Strength: paper and code. Caveats: tested on Mini-SWE-Agent and OpenHands, not on Claude Code or Codex CLI. Another study found structure-aware retrieval can also make things up to 28.14% more expensive. For a coding-agent harness: enrich the existing search output, and adopt only if an A/B shows a drop in cost per merged PR.

## Details

Reported Dec 23.

## Sources

- [SWELSP (arXiv 2612.29124)](https://arxiv.org/abs/2612.29124)
- [SWELSP code](https://github.com/THU-WingTecher/swelsp)
- [Structure-aware retrieval cost study](https://arxiv.org/abs/2609.30725)
