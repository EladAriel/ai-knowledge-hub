# METH-321: Give the agent four named reasons to stop

## Summary

Models differ a lot in when they stop to ask you and when they push ahead. The fix: the agent stops only for one of four reasons and starts its message with that word: Irreversible, Beyond what I asked, Unclear, or Blocked. Why: EscalationBench tested 8 models over 15,360 runs. Among six models with about the same accuracy, the rate of unsafe actions ranged from 6.7% to 21.9%. This is a single-author preprint, not peer-reviewed, and it did not test this exact prompt. Anthropic found that only 0.8% of about 1M tool calls looked irreversible, so the "stop" list can stay short (company report). Tomorrow: "Stop and ask only if the next step is Irreversible, Beyond what I asked, Unclear, or Blocked. Start with that word."

## Details

Sources: [EscalationBench](https://nealdes.ai/assets/escalation-bench/escalationbench-paper.pdf); [Anthropic, measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy).

## Sources

- [EscalationBench](https://nealdes.ai/assets/escalation-bench/escalationbench-paper.pdf)
- [Anthropic: measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)
