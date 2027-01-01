# METH-375: Anthropic: "Evidence from scaling agents" (Watch / Adopt-check)

## Summary

It isn't clear what really happens when large teams of agents run over time. What they found: about 43,000 internal agents vs 5,300 employees. A large team reaches the same quality faster with a small addition of compute, measured with a new metric called "team scaling factor". One agent team built bureaucracy for itself: it asked for approval 61,435 times in one day, and recruited 11 more agents just for paperwork. Why it matters: in a multi-agent product, the number of messages and the amount of code created don't show productivity. Overhead per task needs to be measured. (Vendor self-report.) Recommendation: Watch / Adopt-check, low effort: add a metric "approval requests and messages per task" and an overhead budget. 3/5, 3/5.

## Details

Reported Dec 16. The bureaucracy finding led to a related proposal: a cap on agent "bureaucracy" per task.

Dec 31 update: a Dec 31 review recommended trying a stronger single model before adding agents. According to the saved record of that review, one Opus 5.5 made a training step about 1.9x faster, compared with about 1.4x for four Opus 5 agents (Anthropic Institute, Dec 15, company report). The original review message was not available.

## Source notes

### Dec 31 update

Only a partial record of the Dec 31 review is available.

- Try a stronger single model before adding more agents.
- One Opus 5.5 made a training step roughly 1.9 times faster, whereas four Opus 5 agents made it roughly 1.4 times faster (Anthropic Institute, Dec 15, company report).
- The same review also mentioned a single PR Readiness check combining 80+ checks (DEVX-136); the record is cut off at that point.

## Sources

- [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
