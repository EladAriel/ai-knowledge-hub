# METH-263: Making the planning Q&A fast: ask only at real forks, offer a recommended option, and reserve the person for hard-to-undo choices

## Summary

Plan mode and "grill me" skills can turn into a long run of open questions. Many could be answered from the code, or don't change what gets built. You type a lot and still aren't sure which answers mattered. Three practices (Nov 30). 1) The agent checks the repo first, asks only when two answers would lead to different builds, and stops once more questions stop changing the plan. Matt Pocock's grill-me skill tells the agent to look in the codebase instead of asking (single practitioner). In a benchmark, an agent that picked questions by how much each answer would change the outcome asked 1.5–2.7× fewer questions and handled 7–39% more of the unclear tasks (arXiv 2511.08798; tested on tool-calling tasks, not code). 2) Each question offers a few options with the recommended one first, so you react instead of writing; you can still type your own answer. Claude Code's AskUserQuestion already supports multiple choice with an "Other" option, and Cursor's Plan Mode asks clarifying questions before it plans (official docs). Across 58 studies, people chose the preset option much more often, especially when it looked like a recommendation (meta-analysis); defaults make you faster, but you'll mostly go along with them. 3) You decide the choices that are hard to reverse, such as a public API, the data model or security. The agent makes the rest and lists each pick with the option it rejected. Each pick stands unless you reject it. Bezos argues that easy-to-undo decisions should be made fast (2015 letter). In the Waypoint study, 5 of 10 developers admitted approving plans they didn't fully understand; with decisions that stand unless rejected, users felt more in control (4.13 vs 3.25), but review took longer (18 vs 8.2 minutes; arXiv 2611.36197, N=16). The science behind "decision fatigue" is weak: a 23-lab replication found almost no effect (Hagger 2016). The real reason to ask fewer questions is the time and attention each one costs you.

## Details

The CMU "ask when information is missing" result (+74%) and the general structured-plan point were already on METH-256 and METH-252; this row keeps the new Waypoint figures and the grilling practices. Next: add the three lines as one rule, or as a small edit to the grill-me skill; for two weeks, count the questions per plan and how many answers actually changed the plan.

## Sources

- [Matt Pocock grill-me skill](https://github.com/mattpocock/skills/blob/62f43a18177b/skills/productivity/grill-me/SKILL.md)
- [Ask only questions that change the outcome](https://arxiv.org/abs/2511.08798)
- [Claude Code AskUserQuestion](https://code.claude.com/docs/en/tools-reference)
- [Cursor Plan Mode](https://cursor.com/docs/agent/planning)
- [Defaults meta-analysis (58 studies)](https://doi.org/10.1017/bpp.2018.43)
- [Bezos 2015 letter](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm)
- [Waypoint (N=16): stand unless rejected](https://arxiv.org/abs/2611.36197)
- [Hagger 2016: decision-fatigue replication](https://journals.sagepub.com/doi/full/10.1177/1745691616652873)
