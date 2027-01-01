# METH-463: TENANT: enterprise search that learns the internal language (Microsoft) (Pilot)

## Summary

Problem: employees call systems by internal names (for example "HelpMeNext" instead of ServiceNow), and the agent searches in the wrong place. Solution: each data source gets a short profile of nicknames and topics. It is built from the documents and updated from failed searches and clicks, without training a model. Why it matters: in an A/B test in 5 organizations, the ongoing update added 23.8% clicks and cut dissatisfaction by 34.4%, compared with a profile built once. The cost is about 9% more tokens. Caveats: self-reported; a source with little traffic learns slowly. Next: Pilot, medium effort. A cheap start: extract nicknames from the documents once.

## Details

From a Dec 25 review.

Dec 27 update: a Dec 27 review, "Teach search your company's nicknames" (product, devs), covered the same paper (TENANT, Microsoft, arXiv, Dec 23). Problem there: people say "HelpMeNext", but the connector is described as "ServiceNow"; search then looks in the wrong place, or nowhere. Solution: pull nicknames and topics from each source's own docs into a short profile (up to 300 tokens); update it from clicks and signs of dissatisfaction. Numbers: in a four-week A/B test at five companies, updating profiles got 23.8% more clicks and 34.4% less dissatisfaction than a one-time profile; token cost rose 9.1%. Limit: it needs about 1,200 queries to settle, so quiet sources improve slowly; no code is linked. Why it matters: you improve the source descriptions your agent reads, with no router retraining. Next: add the 10 most common internal nicknames to your MCP tool descriptions. The nickname-test eval from the same review is EVAL-084.

## Source notes

### Dec 25 review

- **Problem:** Employees refer to systems by internal names, for example calling ServiceNow "HelpMeNext", and the agent consequently searches in the wrong place.
- **Solution:** Each data source receives a short profile listing nicknames and topics. The profile is created from the documents and updated based on unsuccessful searches and clicks, without training a model.
- **Findings:** In an A/B experiment in 5 organizations, continuously updating the profile increased clicks by 23.8% and reduced dissatisfaction by 34.4%, compared with a profile created only once. The cost is approximately 9% more tokens.
- **Caveats:** The results are self-reported. A source that receives little traffic will learn slowly.
- **Next step:** Pilot, medium effort. An inexpensive starting point is to extract nicknames from the documents once.

### Dec 27 review

- Audience: product teams and developers.
- **Problem:** Users refer to a system as "HelpMeNext", while the connector's description calls it "ServiceNow". As a result, search looks in the wrong location or fails to look anywhere.
- **Solution:** Extract nicknames and topics from each source's own documentation into a short profile of no more than 300 tokens. Update the profile using clicks and indications of dissatisfaction.
- **Results:** In a four-week A/B test across five companies, profiles that were updated received 23.8% more clicks and 34.4% less dissatisfaction than profiles created once. Token cost increased by 9.1%.
- **Limitations:** The profile needs roughly 1,200 queries to stabilize, so sources with little activity improve slowly. No code is linked.
- **Relevance:** This improves the descriptions of sources that the agent reads, without requiring the router to be retrained.
- **Next step:** Add the 10 most frequently used internal nicknames to your MCP tool descriptions.

## Sources

- [TENANT (arXiv)](https://arxiv.org/abs/2612.39876)
