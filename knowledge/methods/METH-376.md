# METH-376: More Agents, More Echo (Pilot)

## Summary

When the correct information is held by only one agent, the system follows what everyone knows. As more agents are added, accuracy drops. Solution: each agent broadcasts an 8-byte "fingerprint" for each fact, and passes on only what the receiver is missing. No training is needed. Numbers: on Gemma accuracy rose from 30% to 93.8%. With 17 agents it stayed above 91%, vs 10.2% without the method. (Authors' results only.) Recommendation: Pilot, low effort. 4/5, 2/5.

## Details

Reported Dec 16. Code: EonHao/AgentEcho.

## Sources

- [More Agents, More Echo (arXiv 2612.24280)](https://arxiv.org/abs/2612.24280)
- [AgentEcho code](https://github.com/EonHao/AgentEcho)
