# METH-232: Skills help, but the measurement is noisy and agents often don't use them (Adopt-check)

## Summary

Teams add or drop skills based on one benchmark, and assume the agent actually reads them. SkillsBench has grader dependence, empty skill folders, and a harness that quietly added 48 skills. The claim that skills "hurt" on some tasks is not significant. MedSkill shows an average 44-point gap between an agent that has a skill available and one that is told to read it (they call this EBU), and a gap of up to 39 points between different harnesses on the same model. Why it matters: don't remove a skill because of one benchmark score, and check that the agent actually uses it. The topic returns after 21–22 November (skills wearing out, and harness evolution). Next step: Adopt-check. Add an eval that compares "skill available" with "skill instructed." Effort: low. arXiv 2611.33943 and 2611.34250.

## Details

Reported Nov 27. See also METH-198 (skills wear out when rewritten without feedback) and DEVX-074 (a hook that makes skills actually fire).

## Sources

- [SkillsBench critique](https://arxiv.org/abs/2611.33943)
- [MedSkill-E²](https://arxiv.org/abs/2611.34250)
