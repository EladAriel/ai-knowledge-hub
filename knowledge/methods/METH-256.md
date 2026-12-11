# METH-256: Report formats that speed up decisions: assumptions, a handoff block, go/no-go, and a short ADR

## Summary

A Nov 30 review collects four formats, each with a source they checked, that add a section to a template rather than a new tool. Assumptions + doubts: opening with Assumed: and Not sure: lists. A CMU benchmark found that asking about missing information raised task success by up to 74%; a 404-person study (FAccT'24) found that "I'm not sure" wording made people rely less on wrong answers. Handoff block (I-PASS): a status line, open actions with an owner, and if X happens, do Y. A hospital study cut medical errors by 23% and did not make handoffs longer; this is medicine, not software. Go/no-go: four yes/no stop questions at the end of the PR (CI weakened? Tests removed? New helpers that already exist? Rollback plan?). A surgical checklist cut deaths from 1.5% to 0.8%; GitHub treats any change that weakens CI as a hard stop. Short decision record: Nygard's Context / Decision / Consequences. Recorded decisions improved understanding and took no extra time; the short template beat MADR in a test of 33 students (weak evidence). The often-quoted claim that pre-mortems are "30% better" was left out, because it is not in the original 1989 paper.

## Details

Next: paste a short footer (Plan, Claims, Assumed / Not sure, go/no-go, Open actions) into the PR template or a Cursor rule, and for two weeks note which section changed each decision.

Dec 4 update: two new report practices are on METH-289 (Tried and failed / Workarounds / Not verified / Remaining risks) and METH-290 (name 1–3 risky file:line spots, not a confidence score). This item stays the Nov 30 formats (Assumed / I-PASS / go/no-go / short ADR).

## Sources

- [Ambig-SWE: asking about missing information](https://arxiv.org/abs/2502.13069)
- [I'm Not Sure, But... (FAccT'24)](https://arxiv.org/abs/2405.00623)
- [I-PASS handoff study (NEJM 2014)](https://www.nejm.org/doi/full/10.1056/NEJMsa1405556)
- [Surgical Safety Checklist (NEJM 2009)](https://www.nejm.org/doi/full/10.1056/NEJMsa0810119)
- [ADR templates compared](https://arxiv.org/abs/2604.27333)
- [Tried-and-failed and risky-spot report blocks (see METH-289, METH-290)](https://arxiv.org/abs/2610.20003)
