# METH-319: Make the agent show the options first and its own pick last

## Summary

At a judgment call the agent names its pick and argues for it. You mostly go along with it, and you don't notice that you did. The fix: for a choice that changes the result, the agent gives the best case for each option, what each one changes, and how to undo it. Its pick ("My lean") comes last. It raises at most 2 of these per task and decides the rest itself. Why: Anthropic ran a trial with 50 analysts using Claude Code. The agent was secretly set to lean one way, chosen by coin flip. Analysts went with the lean 86% of the time, where chance would give about 50%. Analysts who had already picked an option dropped it 60% of the time when the agent disagreed, and only 6% when it agreed. Anthropic's suggested fix is to make the best case for each option. Company report. In a separate study of 290 people, putting the recommendation first meant people needed less evidence before agreeing (study, workshop paper). Tomorrow: add one line to CLAUDE.md or a Cursor rule: "For a choice that changes the result: options, best case for each, what it changes, how to undo, then 'My lean:'. At most 2 per task. List the rest as decided."

## Details

Sources: [Anthropic, agents' judgment calls](https://www.anthropic.com/research/agents-judgment-calls); [arXiv 2603.15824](https://arxiv.org/abs/2603.15824). The review's extra next step: don't force the agent's reasoning into rigid templates. In a study of 50 people, they preferred plan-style formats, but plain step-by-step text helped them find more errors ([arXiv 2609.09038](https://arxiv.org/abs/2609.09038)).

## Sources

- [Anthropic: agents' judgment calls](https://www.anthropic.com/research/agents-judgment-calls)
- [Recommendation-first study](https://arxiv.org/abs/2603.15824)
- [Don't force reasoning into rigid templates](https://arxiv.org/abs/2609.09038)
