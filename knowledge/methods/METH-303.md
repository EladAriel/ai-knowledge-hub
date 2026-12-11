# METH-303: Stop review loops that never end

## Summary

When an agent writes the code and another agent reviews it, they can keep each other busy for a long time. At Anthropic, one PR went through more than 50 rounds of review and fixes in one night. When they checked, about 59% of what the reviewer kept flagging was old code it had already seen in its first pass, not new bugs. The fix: allow 3 rounds at most. After that, the reviewer asks the author to rethink the approach. After the first few passes, review only the new diff. Name the kind of bug, so every instance gets fixed at once. Never post the same finding twice. Company report (Anthropic, Oct 2026): over the same months, merged PRs more than doubled and the share of reverts fell by more than 40%.

## Details

The same Anthropic post is already the source of PIPE-002 (layered review, and the doubled-merges / fewer-reverts figures). This row keeps the new loop-limit evidence (50 rounds, 59% old findings, review only the new diff, name the bug type). argues for a code-checked stop (no open important findings) rather than a fixed round cap; these can be used together. Next: add 3 lines to REVIEW.md or.cursor/BUGBOT.md: Max 3 rounds, then question the approach. After that, review only the new diff. Report the bug type, not one line.

## Sources

- [Anthropic: solving code review (50-round loop, 59% old findings)](https://claude.dev/blog/solving-code-review-at-anthropic/)
