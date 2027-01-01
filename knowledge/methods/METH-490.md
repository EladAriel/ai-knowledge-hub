# METH-490: Tag each line of a handoff note with its status

## Summary

Problem: when one agent passes work to the next, the wording changes what things mean. A requirement becomes a suggestion. An open question becomes a conclusion. Predicted results get read as tested ones. Fix: start each line of a handoff or resume note with a tag: MUST / OPTION / OPEN / DONE (tested) / EXPECTED (not run). Why: across 360 tasks, 16.8% of single-step handoffs changed what status a claim had. Agents reversed 32.7% of decisions even when all the facts were still there. Calling a plan a "commitment" made agents follow it more, but they were not more accurate. Flagging open issues sometimes made agents wait when they should have acted. A case study of 12 Claude Code handoffs found the good ones kept "predicted" apart from "tested". Next: add one line to CLAUDE.md: "In handoff notes, start every line with MUST / OPTION / OPEN / DONE-tested / EXPECTED-untested." Watch whether the tags make agents too cautious; if they hold back when the evidence says go, keep OPEN only for truly blocking items.

## Details

From a Dec 28 review on report formats for faster decisions. The same 16.8% figure appeared as the new term "handoff drift" in a Dec 26 review (METH-467).

## Source notes

### Problem

- When work is transferred from one agent to another, changes in wording can alter meaning.
- A requirement may turn into a suggestion, an unresolved question may turn into a conclusion, and predicted results may be interpreted as results that were tested.

### Fix

Begin every line of a handoff or resumption note with one of these tags:

- **MUST**
- **OPTION**
- **OPEN**
- **DONE** (tested)
- **EXPECTED** (not run)

### Findings

- Across 360 tasks, 16.8% of handoffs between two agents changed the status of a claim.
- Agents overturned 32.7% of decisions even though all of the facts remained available.
- Describing a plan as a "commitment" increased how often agents followed it, without improving their accuracy.
- Marking issues as open sometimes caused agents to wait in situations where they should have proceeded.
- A case study of 12 handoffs in Claude Code found that successful handoffs distinguished "predicted" from "tested".
- Evidence: arXiv 2612.40097 is a preprint; arXiv 2612.13980 is a case study and is considered weak evidence.

### Next step

- Add this instruction to CLAUDE.md: "In handoff notes, start every line with MUST / OPTION / OPEN / DONE-tested / EXPECTED-untested."

## Sources

- [Handoff status drift study (arXiv, preprint)](https://arxiv.org/abs/2612.40097)
- [Claude Code handoffs case study (arXiv, weak)](https://arxiv.org/abs/2612.13980)
