# EVAL-081: Eval: the "no winner" test

## Summary

Under a day, from the Dec 26 review. Write 10 questions where two sources disagree and no rule says who wins. Add 10 where a clear rule does. Ask each one 3 times. Pass: it flags the conflict every time in the first group, and picks the right source every time in the second.

## Details

From a Dec 26 review (stage: ingestion). This goes one step past the Oct 31 planted-conflict test (EVAL-023): that test always had a trusted source, and this one also checks the case where nobody wins. It is the eval counterpart of Evalogy (METH-461), item 2 in the same review. It goes with PIPE-071.

## Source notes

### Procedure

The "no winner" test is an evaluation that takes under a day.

1. Write 10 questions in which two sources disagree and no rule specifies which source wins.
2. Add 10 questions in which a clear rule does determine the winner.
3. Ask each question 3 times.

### Passing criterion

- In the first group, the system flags the conflict every time.
- In the second group, it selects the correct source every time.

### Relation to earlier tests

- This extends the planted-conflict test from Oct 31. In that test there was always a trusted source; this test also covers situations where neither source wins.

## Sources

- [Evalogy repo](https://github.com/rinaldofesta/evalogy)
