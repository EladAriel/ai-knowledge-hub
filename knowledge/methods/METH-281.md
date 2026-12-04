# METH-281: Use a planner and workers, not agents that coordinate with each other

## Summary

Equal agents that share a task list and lock files spend their time waiting on each other and avoid the hard tasks. The fix: split the roles. One planner writes the tasks. Each worker takes one task, finishes it and pushes, without talking to the other workers. A judge decides whether to run another round, and each round starts fresh. With locks, Cursor found that "twenty agents would slow down to the effective throughput of two or three." With no structure, the agents "became risk-averse." Cursor also dropped its separate merge-fixer agent, because the workers could handle conflicts themselves. Strength: company report (Cursor, January 2026; older report).

## Details

Complements METH-254 (one writer per module). Next: use one planning session that writes task files, and give each agent exactly one file. Start a fresh session for each round.

## Sources

- [Cursor: scaling agents (Jan 2026)](https://cursor.com/blog/scaling-agents)
