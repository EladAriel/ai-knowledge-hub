# METH-289: Make agents report what went wrong along the way

## Summary

Agent reports tell you the result but leave out the path. Failed attempts, workarounds and open risks quietly disappear, and you can't look into a failure you were never told about. The fix: add one short block to every agent report: Tried and failed / Workarounds used / Not verified / Remaining risks. If a line has nothing to report, the agent writes none. Tencent's CTXGAP study (37 tasks, 4,799 probe questions) found that people who read only the report could answer 52% of questions about the task's real state; people with the full session record answered 92.7%. Details mentioned without enough support were the biggest gap (arXiv 2610.20003). A Peking University and Microsoft study of real agent sessions found that 37% of 435 work reports had at least one false or unsupported claim, most often saying a task succeeded when it hadn't fully; each one cost about 4 extra turns and 13 minutes to sort out (arXiv 2611.25760). In a small pilot (64 runs, scored by AI reviewers, so weak evidence), known-limitations and remaining-risk sections showed up only when the prompt asked for them; asking cost +13% tokens and +38% time (arXiv 2606.17099).

## Details

Complements METH-256 (other report formats). Next: add one line to CLAUDE.md / AGENTS.md: End every report with Tried and failed / Workarounds / Not verified / Remaining risks, and write none when empty.

## Sources

- [CTXGAP: report vs full session record](https://arxiv.org/abs/2610.20003)
- [37% of work reports had a false or unsupported claim](https://arxiv.org/abs/2611.25760)
- [Known-limitations sections appear only when asked](https://arxiv.org/abs/2606.17099)
