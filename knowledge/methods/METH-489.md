# METH-489: Give every rule shared by two agents one owner

## Summary

Problem: each agent's part can be correct while the whole is wrong. Fix: before splitting work, list the rules that cross the boundary (rounding, IDs, dates, errors). Name one owner for each. Why it matters: in Claude Code tests, an 8-step invoice job passed 9 of 10 runs with 2 or 4 agents and 0 of 10 with 8. Every failure was the same rounding rule, split between two agents. They discussed it every time and never settled it. Naming a coordinator gave no reliable improvement. Strength: preprint, 1,902 runs on small synthetic tasks with an older model, Sonnet 4.6. Next: add one line to your split plan: "Shared rule → owner → test that proves it." If two steps share a tricky rule, give both to one agent.

## Details

From a Dec 27 review on managing multiple agents. A corresponding coding-agent harness practice is to keep one shared rules file for parallel workers.

## Source notes

### Problem and fix

- **Problem:** The portion of work completed by each individual agent may be correct, while the combined result is incorrect.
- **Fix:** Before dividing the work, identify the rules that span the division between agents, such as rules for rounding, identifiers, dates, and errors. Assign a single owner to each of these rules.

### Findings

- In tests with Claude Code, an invoice task consisting of 8 steps succeeded in 9 of 10 runs when performed by 2 or 4 agents, and in 0 of 10 runs when performed by 8 agents.
- All failures involved the same rounding rule, which was handled by two different agents. The agents discussed the rule in every case but never resolved it.
- Designating a coordinator did not produce a consistent improvement.
- Evidence: a preprint with 1,902 runs on small synthetic tasks, using an older model, Sonnet 4.6.

### Next step

- Add the following line to your plan for dividing work: "Shared rule → owner → test that proves it."
- If two steps depend on the same difficult rule, assign both steps to a single agent.

## Sources

- [When Agents Coordinate (arXiv 2608.16801)](https://arxiv.org/abs/2608.16801)
