# METH-293: Freehand (Microsoft): a minimal harness beats the official ones (Pilot)

## Summary

Leading harnesses fix prompts, tools, timeouts and compaction in advance. For strong models that is a cage. Freehand gives one bash tool, memory that the model itself edits (transcript.json), and a gauge of context, cost and time on every turn. The model decides the rest. The authors report that it beat Codex, Claude Code and Gemini CLI in all 11 setups, by 5.1 points on average and at 49% lower cost. With weaker models the official harness wins again. These are the authors' results only. This was the fifth day in a row the harness came up (HarnessTax the day before). Code: github.com/microsoft/FreeHand. Recommendation: Pilot. Effort: medium. Effectiveness 4/5, hype 3/5.

## Details

Reported Dec 5. Next: run an A/B on real tasks with a frontier model. The repo is a source on this row, not a separate TOOL row. See also METH-285 (HarnessTax).

## Sources

- [Freehand (arXiv 2612.02442)](https://arxiv.org/abs/2612.02442)
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand)
