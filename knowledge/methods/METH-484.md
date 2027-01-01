# METH-484: Cost check: what the extra model calls of a multi-agent system add (Pilot)

## Summary

Problem: multi-agent systems add steps such as voting between agents and checking, without measuring whether they are worth the price. Finding: an agent cost 1.3–2.9 times a direct call to the same model, and was not more accurate. Voting by 3 agents, or checking, cost 3.5–4.5 times, with no significant improvement (Claude alone: 87.1%). A Claude checker raised a Kimi agent from 80.0% to 87.7%, but the checker alone reached 87.3%. When one agent failed, the system reported success even when the other two disagreed. Why it matters: another case where the simple harness wins. Caveat: only one system was tested, on American questions without tools. Simplifying the harness is a recurring topic (Dec 12, 14, 18, 23 and 26). Next: Pilot, low effort: compare each checking or voting step with a direct call, and with the checker alone (4/5, hype 1/5).

## Details

From a Dec 28 review. This study (arXiv 2612.40969) overlaps with existing coding-agent harness topics.

## Source notes

### Problem and findings

- **Problem:** Multi-agent systems introduce additional steps, such as voting among agents and verification, without measuring whether those steps justify their cost.
- An agent cost between 1.3 and 2.9 times as much as a direct call to the same model, without being more accurate.
- Voting among 3 agents, or adding a verification step, cost 3.5–4.5 times as much and produced no statistically significant improvement. Claude by itself scored 87.1%.
- Adding a Claude checker improved a Kimi agent from 80.0% to 87.7%, but the checker on its own achieved 87.3%.
- When one agent failed, the system reported success even though the other two agents disagreed.

### Relevance and caveats

- This is another example in which the simpler harness performs best.
- Only one system was evaluated, using American questions and no tools.
- Simplifying the harness is a recurring subject (Dec 12, 14, 18, 23, and 26).

### Next step

- **Pilot**, low effort. Compare every verification or voting step against a direct call and against the checker working alone. Ratings: 4/5; hype 1/5.

## Sources

- [Multi-agent overhead cost study (arXiv)](https://arxiv.org/abs/2612.40969)
