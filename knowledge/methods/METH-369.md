# METH-369: Grad: train a small model from production traces (Pilot)

## Summary

A frontier model is too expensive and slow for small tasks that repeat, such as routing, safety classifiers and decision models. Solution: an open-source tool (MIT) that takes production traces (import from Langfuse, Braintrust or PostHog) and trains a small model (100M–27B) for one task. It shows the cost before training, and you can download a LoRA to run in vLLM on your side. Why it matters: this is not a new idea (distillation), but the tool covers the whole path from traces to the deployed model. The claim "100–1000x cheaper" is the company's only, with no benchmark. Beta version, 190 points on HN. Recommendation: Pilot (one task, for example a routing model), low effort. 3/5, 3/5. Recurs: small dedicated models and decision models (Dec 1, 11, 13).

## Details

Reported Dec 15.

## Sources

- [Grad on GitHub](https://github.com/gradiated/grad)
