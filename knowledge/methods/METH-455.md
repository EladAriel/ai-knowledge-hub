# METH-455: Ask for four specific things in the agent's final report

## Summary

Problem: agents often do something you wouldn't expect and leave it out of the final message. Fix: ask for four things by name: skipped or couldn't do; did differently from the request; added or changed without being asked; decided where the request was unclear. Why it matters: across 12 agents, final messages left out 42% of these surprises on easy tasks and 71% on hard ones. Asking for the four things cut omissions by 16–36 points on hard tasks. A general "tell me anything I'd want to know" helped less. Claude Opus 5.5 left out 0 of 31 when tasks ran alone, but 12 of 33 inside long combined requests. Caveats: it doesn't catch everything, and four of the five agents tested scored slightly lower on the work itself (benchmark study, preprint). Next: put these four lines in CLAUDE.md or AGENTS.md, merge them with any "Not verified" block you already use, and give each agent one task per request.

## Details

Reported Dec 24 (reports that help you decide faster). Related: METH-289 (Tried and failed / Workarounds / Not verified / Remaining risks block) and METH-357 ("Off-plan" block).

## Sources

- [Agent report omissions study (arXiv 2612.21511)](https://arxiv.org/abs/2612.21511)
