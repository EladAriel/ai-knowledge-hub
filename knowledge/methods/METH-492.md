# METH-492: Have the agent list which memory it used

## Summary

Problem: agents carry memory between sessions, but you can't see which saved rule or fact shaped a result. Fix: the report adds one line, "Memory used: …". New memories show up as proposals you approve or edit. Why: in a 132-person study, developers who could see and edit the agent's memory did significantly better at the task, with no added workload. A week-long trial with 9 developers fit everyday work (study, preprint). Next: ask Claude Code or pi to end each report with "Memory/rules used" and "Proposed new memory".

## Details

From a Dec 28 review.

## Source notes

### Problem and fix

- **Problem:** Agents retain memory across sessions, yet the user cannot tell which stored rule or fact influenced a given result.
- **Fix:** Include a line in the agent's report stating "Memory used: …". Present new memories as proposals that the user can approve or modify.

### Findings

- A study with 132 participants found that developers who were able to view and edit the agent's memory performed significantly better on the task, without experiencing additional workload.
- A trial lasting one week with 9 developers showed that the approach fitted into their day-to-day work.
- Evidence: a study published as a preprint.

### Next step

- Ask Claude Code or pi to finish every report with two sections: "Memory/rules used" and "Proposed new memory".

## Sources

- [Visible, editable agent memory study (arXiv, preprint)](https://arxiv.org/abs/2611.24165)
