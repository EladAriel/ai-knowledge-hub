# METH-334: A safety monitor does not survive a model swap (Adopt)

## Summary

Monitors that worked well can drop to guessing level and even flip (mark safe behavior as harmful, and the reverse) after the model or environment is changed, even when upgrading to a stronger model. The fix: re-check on every change. As few as 20 labeled examples predicted better than more sophisticated statistical methods. The paper proposes a framework (SELECT TRUST) that decides when there is enough evidence to trust an existing monitor. Why it matters: every upgrade of a model, tools or permissions quietly breaks the guardrails. This continues the agent-control topic (Drift Monitor from 4.12). Next: Adopt, low effort. Add a small labeled set for testing the monitors to the model-upgrade process.

## Details

Reported Dec 10.

## Sources

- [Safety monitor does not survive a model swap](https://arxiv.org/abs/2612.14846)
