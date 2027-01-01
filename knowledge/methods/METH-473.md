# METH-473: Make every fix name the PR it repairs

## Summary

Problem: bad agent PRs are rarely reverted. They get quietly patched, so you never see the real failure rate. Fix: every fix says "Fixes a regression from #123". Then count them monthly. Why it matters: one developer traced 84,589 merged PRs in 200 public repos for 28 days. 13.7% of agent PRs were reverted or fixed, vs 7.0% of human PRs. Only 0.2% were reverted. At equal PR size, the gap shrank to about 1 point, which may be no gap at all. Human review showed no clear difference for agent PRs. Passing CI went with about 2 fewer bad merges per 100. Caveats: single practitioner; shows links, not causes. AI raters confirmed under half of the flagged agent PRs as real defects. Try: add that one line to AGENTS.md or CLAUDE.md. Spend your own review time on what CI can't see: where the code runs and what else calls it.

## Details

From a Dec 26 review on processing agent output.

## Source notes

### Problem and fix

- **Problem:** Defective pull requests from agents are seldom reverted. Instead, they are quietly corrected later, which hides the actual failure rate.
- **Fix:** Require every fix to state "Fixes a regression from #123", and count these fixes each month.

### Findings

- A single developer followed 84,589 merged pull requests in 200 public repositories over 28 days.
- 13.7% of pull requests created by agents were reverted or required a fix, compared with 7.0% of human pull requests.
- Only 0.2% were actually reverted.
- When comparing pull requests of the same size, the difference fell to roughly 1 percentage point, which could mean there is no difference at all.
- Human review did not show a clear difference for agent pull requests.
- Passing CI was associated with approximately 2 fewer bad merges per 100.

### Caveats

- This is the work of a single practitioner and shows associations rather than causes.
- AI raters confirmed fewer than half of the flagged agent pull requests as actual defects.

### Try it

- Add the single instruction to AGENTS.md or CLAUDE.md.
- Focus human review time on aspects that CI cannot detect: where the code executes and what other code calls it.

### Next steps

1. Add the OPEN-concern instruction to the review prompt (METH-471).
2. Try the refutation step on the next pull request that receives blocking comments (METH-472).
3. Start identifying the original pull request in every fix, and count the cases after a month.

## Sources

- [What happens after an agent pull request merges (Dec 17)](https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges)
