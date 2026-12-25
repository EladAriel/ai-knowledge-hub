# METH-419: Token Reduction Is Not Cost Reduction: compressing output can raise the bill

## Summary

A paired experiment on 2,848 Claude Code runs with real API billing (103 tasks, 7 repos), testing whether compressing tool output through hooks or a proxy really lowers the bill. Aggressive compression (RTK-ML) cut 38.4% of tool-output tokens, but raised the bill by 6.8% (95% CI: +2.8% to +11.3%). The Headroom proxy raised the bill by 48.4% (+42.3% to +55.0%). The correlation between tokens cut and cost saved was weak (r = 0.15). Evidence: paper / empirical benchmark. Takeaway for a coding-agent harness: don't add a proxy or hook layer for output compression without measuring, and judge every change by dollar cost per successful task, not by tokens cut.

## Details

Reported Dec 20. Related: METH-384 (Frames).

## Sources

- [Token Reduction Is Not Cost Reduction (arXiv 2607.12161)](https://arxiv.org/abs/2607.12161)
