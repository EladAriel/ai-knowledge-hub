# METH-406: LangChain raven-1: a dedicated model for evaluating agent trajectories (Pilot)

## Summary

Problem: traces of long-running agents reach hundreds of thousands and millions of tokens. A frontier model is too expensive to check 100% of traffic, and regular decision models cut the context and miss failures. Solution: a trajectory model that reads up to 5M tokens, answers several eval questions in one pass, and returns evidence spans that point straight to the relevant message and tool call. Why it matters: it enables continuous eval on all production traffic without sampling. Maker's claim only: 90% of Opus 5.5's accuracy at 450x lower cost ($1.14 per 1,000 runs). A direct continuation of this week's wave of decision models. Next: Pilot, low effort (free for now on the Vercel AI Gateway).

## Details

Reported Dec 20. Caveat: it is a vendor-dependent evaluation service. Related: METH-385 (Gemini Decision 2).

## Sources

- [LangChain raven-1](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories)
- [Free on Vercel until Dec 31](https://vercel.com/changelog/raven-1-now-available-on-ai-gateway-for-free)
