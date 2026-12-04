# METH-244: TrojanMaxxing: agents edit a model's weights directly, with no training, to plant a backdoor

## Summary

Until now, planting a backdoor required training. In this paper, agents (Claude Opus 5.5 and Mythos 5.2) read a vision-language model's weights and edit them directly, plus an invisible visual trigger. Attack success was 93–100% on content filtering and 78–100% on OCR, while normal accuracy stayed intact. Any untrusted open model is a risk even without malicious training. Recommendation: Adopt as a check. Effort: low.

## Details

Reported Nov 30. Same idea as Weight-Space Programming and Self-rewriting, reported on 3 November and 21 November (METH-081), now used as an attack. Fourth day of the supply-chain theme (22, 28, 29 November). Academic, and no repo was found. Next: download only from verified sources, pin by hash, and run behavioral tests after every model swap. The product action is supply-chain hygiene, not a reproduction of the original Weight-Space Programming claims.

## Sources

- [TrojanMaxxing](https://arxiv.org/abs/2611.27425)
