# PIPE-069: Pipeline: feedback & monitoring — check runs that succeeded only after retries, and group repeated errors weekly

## Summary

The feedback-and-monitoring angle (Dec 24): check the runs that succeeded only after retries, because users never complain about them and the cause stays hidden. Group the repeated errors once a week, make one fix per cause, and have a person review each fix.

## Details

Stage: feedback & monitoring. It goes with GitHub's Qubot (METH-448), whose weekly job finds failures that keep repeating in session logs and opens one pull request with a fix. This differs from earlier feedback-and-monitoring angles (PIPE-033 gap mining, PIPE-061 fresh test questions). The neighbor-damage eval is EVAL-079.

## Sources

- [Qubot season two (GitHub blog, Dec 22)](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)
