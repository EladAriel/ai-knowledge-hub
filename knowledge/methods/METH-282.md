# METH-282: Claude Code agent teams: a size limit, a done check, and a plan-review trap

## Summary

Teams burn tokens, teammates mark work done too early, and plan review can quietly not happen. The fix: start with 3 to 5 teammates and 5 to 6 tasks each. Add one TaskCompleted hook that runs the tests. If the tests fail, the hook exits with code 2 and the task can't be marked done. The docs say "three focused teammates often outperform five scattered ones" and that token costs grow in step with team size. The trap: unless you changed a teammate's permission mode, Claude Code approves its plan "as soon as the request arrives, without the lead reviewing it." Strength: official docs.

## Details

This is about Claude Code's agent-teams feature, not the Fable 5.2 scaling study on METH-135. Next: add a single TaskCompleted test hook to `.claude/settings.json`, and keep teams at 3. If you use agent teams, check the permission mode before you trust that a plan was reviewed.

## Sources

- [Claude Code agent teams docs](https://code.claude.com/docs/en/agent-teams)
