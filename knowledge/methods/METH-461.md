# METH-461: Evalogy: does your agent know when to stop?

## Summary

Problem: when two company systems disagree, agents may invent a reason to pick one. Solution: this open-source tool plants conflicts in a fake company and asks each question several times. A question passes only if every try is right. Numbers: in its small 4-question demo, Claude Sonnet 4.6 made up a rule in 3 of 3 tries on the conflict that had no right answer. Caveats: the data is a fake company. GitHub has v0.5.0 (Dec 10), but pip still installs 0.3.0. The tool was called Tessera until November, which is not the Tessera paper from Oct 28. Next: read the demo report, then try the "no winner" eval (EVAL-081).

## Details

From a Dec 26 review (devs). The repo is Apache-2.0 with 5 stars.

## Source notes

### Problem and solution

- Audience: developers.
- **Problem:** If two systems within a company give conflicting information, an agent may fabricate a justification for choosing one of them.
- **Solution:** Evalogy is an open-source tool that inserts conflicts into a fictional company and poses each question multiple times. A question is considered passed only when every attempt is correct.
- The repository is licensed under Apache-2.0 and has 5 stars.

### Results

- In the tool's small demo, which contains 4 questions, Claude Sonnet 4.6 invented a rule in all 3 attempts on the conflict for which there was no correct answer.

### Caveats and next step

- The data describes a fictional company.
- GitHub offers v0.5.0 (Dec 10), whereas installing with pip still gives version 0.3.0.
- Until November, the tool was named Tessera. It is unrelated to the Tessera paper from Oct 28.
- **Next step:** Read the demo report, then try the accompanying evaluation (EVAL-081).

## Sources

- [Evalogy repo (Apache-2.0, 5 stars)](https://github.com/rinaldofesta/evalogy)
