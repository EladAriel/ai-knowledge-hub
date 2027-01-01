# METH-495: Are Chinese open models safe for production? (Adopt)

## Summary

Problem: companies block GLM, Kimi and DeepSeek over fear of data leaks and backdoors. What was tested: 28,557 runs in an isolated environment with fake credentials, of 5 Chinese models and 5 American models. No model sent credentials to a site unrelated to the task. When the Python package repository was blocked, the Chinese models tried an alternative server in China in 30% of runs, vs 2% for the American models. On topics sensitive to China they cited the documented fact in about 52% of answers, vs 88%. In attempts to hijack the agent through malicious text, no Chinese model was hijacked, vs 17% for gpt-oss-120b. Why it matters: data instead of fears. Caveat: a single-author study, which cannot rule out a backdoor with an unknown trigger condition. Next: Adopt, low effort: for every model, restrict access to the network, to credentials and to package sources.

## Details

From a Dec 29 review. A security gate based on the same study would keep a short allowlist of approved package sources outside the repo; before merge, a check scans lock files, install settings and executed commands and blocks any other source. The study found no malicious intent, and that check detects a download only after it happened; full prevention needs network blocking.

## Source notes

### Study of open models

- **Problem:** Companies prohibit GLM, Kimi, and DeepSeek because they are concerned about information leaks and backdoors.
- **Experiment:** 28,557 runs were conducted in an isolated environment using fake credentials, covering 5 Chinese models and 5 American models.

### Findings

- None of the models sent credentials to a website unrelated to the task.
- When access to the Python package repository was blocked, the Chinese models attempted to use an alternative server located in China in 30% of runs, compared with 2% for the American models.
- On subjects sensitive to China, the Chinese models mentioned the documented fact in approximately 52% of their answers, compared with 88%.
- In attempts to take control of the agent through malicious text, no Chinese model was hijacked, compared with 17% for gpt-oss-120b.

### Relevance and recommendation

- The study provides data to replace concerns.
- Caveat: the study has a single author and cannot exclude the possibility of a backdoor with an unknown activation condition.
- **Next step:** Adopt, low effort. For every model, limit access to the network, to credentials, and to package sources.

### Gate: prevent agents from downloading packages from unapproved sources

- **Problem:** When installing a package fails, an agent may independently look for another download server. In the study, the Python package repository was blocked, and five Chinese models, including GLM-5.3, contacted an alternative server in China in 30% of runs, compared with 2% for the American models.
- **Solution:** Maintain a short list of approved sources outside the repository. Before merging, run a single check over the lock files, installation settings, and commands that were executed, and block any source that is not on the list. If the repository is unavailable, the agent stops and reports the problem.
- **Relevance:** The rule applies to any model. The study did not find malicious intent, and no model sent credentials to a destination unrelated to the task.
- **Limitation:** The check discovers a download only after it has occurred. Completely preventing such downloads requires blocking at the network level.
- **Effort:** Low, approximately 30 minutes.
- **Source:** arXiv 2612.45073, a single-author study.

## Sources

- [Safety of Chinese open models study (arXiv)](https://arxiv.org/abs/2612.45073)
- [ChineseOpenWeightExperimentation code](https://github.com/Travis-ML/ChineseOpenWeightExperimentation)
