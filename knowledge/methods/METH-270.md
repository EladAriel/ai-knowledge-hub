# METH-270: CI failure summaries that quote the log, not guess at it

## Summary

Agent CI logs are huge. At Google, a failing test produced 11,058 log lines on average. A summary that guesses is worse than having no summary. The fix: every diagnosis uses the same three parts — Conclusion / Investigation Steps / Most Relevant Log Lines (each with file and line). One hard rule: no conclusion without a log line behind it. If the cause isn't in the log, it says which log it needs. Google's Auto-Diagnose found the right root cause in 64 of 71 real failures (90%). People rated it "not helpful" only 5.8% of the time, across 22,962 authors (arXiv 2604.12108). Strength: company report (ICSE 2026).

## Details

Next: add one line to CLAUDE.md or a Cursor rule: "On CI failure, answer as Conclusion / Steps / Log lines (file:line). If the log doesn't show the cause, say so. Don't guess." Read the quoted lines first.

## Sources

- [Google Auto-Diagnose (ICSE 2026)](https://arxiv.org/abs/2604.12108)
