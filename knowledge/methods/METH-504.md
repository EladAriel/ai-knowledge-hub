# METH-504: Agent handoffs with out-of-date information (Pilot)

## Summary

Problem: an agent receives information from another agent that has already changed. Qwen models acted on the old information (33%–100% wrong actions). Closed models did not take wrong actions, but completed only 0%, 0% and 53% of the correct actions. Solution: out of 128 variants, the study found that the new check must both be marked as a "late read" of the system and come with a sentence saying it is more up to date. Why it matters: this small change worked in all 7 models (150 new orders, zero wrong actions), and in 5 of 7 additional models. It is also important to measure both errors and task completion. Caveat: synthetic experiment. Handoffs between agents also came up on Dec 26. Next: Pilot, low effort (3/5, hype 1/5).

## Details

From a Dec 30 review. Related: METH-467 (handoff drift) and METH-490 (tag each line of a handoff note with its status).

## Source notes

### Problem

- An agent may receive information from another agent even though that information has since changed.
- Qwen models acted according to the outdated information, with incorrect actions ranging from 33% to 100%.
- Closed models did not perform incorrect actions, but completed only 0%, 0%, and 53% of the correct actions, respectively.

### Solution

- Among 128 variations tested, the effective approach combined two elements: marking the new check as a "late read" of the system, and adding a sentence stating that this check is more recent.

### Findings

- This minor change was successful with all 7 models, across 150 new orders, with no incorrect actions.
- It also worked with 5 of 7 additional models.
- Evaluations should measure both errors and whether tasks are completed.

### Caveats and next step

- The experiment was synthetic.
- Handoffs between agents were also discussed on Dec 26.
- **Next step:** Pilot, low effort. Ratings: 3/5; hype 1/5.

## Sources

- [Stale information in agent handoffs (arXiv)](https://arxiv.org/abs/2612.45789)
