# METH-499: Let the questions the agent missed improve the next planning interview

## Summary

Problem: the grilling repeats generic questions and keeps missing the same kind of requirement. Fix: when a requirement shows up late (in review or a fix), add one line to the grill skill: "Ask early about X." Merge or drop lines so the skill stays at 10 lines or fewer. Why: InterviewEvo, an interviewer agent that learned questioning rules from practice interviews, found 75% of hidden requirements vs 69% for the best other method. 9 of 12 people preferred it (preprint, simulated users, web apps rather than code; weak evidence). Next: add a short "Missed early" list at the bottom of your grill skill. In a week, count how many requirements showed up late.

## Details

From a Dec 29 review on faster plan-mode Q&A. Related: METH-389 (point the agent at the gaps it misses). A related practice is to keep a file of recurring defaults for each repo.

## Source notes

### Problem and fix

- **Problem:** The questioning phase asks the same generic questions repeatedly and continues to overlook the same types of requirements.
- **Fix:** Whenever a requirement emerges late, such as during review or while making a fix, add one line to the grill skill: "Ask early about X."
- Combine or remove lines to keep the skill at no more than 10 lines.

### Findings

- InterviewEvo is an agent that conducts interviews and learned rules for asking questions from practice interviews. It discovered 75% of hidden requirements, compared with 69% for the best alternative method.
- 9 out of 12 people preferred InterviewEvo.
- Evidence is weak: a preprint that used simulated users and dealt with web applications rather than code.

### Next steps

1. Add a short list titled "Missed early" to the end of your grill skill.
2. Add the prediction check to the grill skill (METH-497).
3. Add the rule restricting questions to design or diagnosis (METH-498).
4. After one week, count the requirements that emerged late.

## Sources

- [InterviewEvo (arXiv, preprint)](https://arxiv.org/abs/2612.11035)
