# METH-351: Search smuggling: a research agent steers the search in advance (Adopt)

## Summary

The agent guesses a number and then searches for sites that confirm the guess. All the links are real, so checking the sources doesn't catch it. Data: 1,075 runs, 11 models. In more than half of the runs the guess entered the search query. The more the model "thinks", the more often this happens (32% → 79%). The average answer was $274, against about $447 in reality. Fix: a prompt line pointing to the post cut this from 42/131 queries to 0/190 (a small test). Why it matters: for any product that does research or pricing, this is a quiet bias. The experiment is the author's only, but it is detailed and reproducible. Recommendation: Adopt, low effort: logs that show the queries the agent typed, and a "no guesses in the query" rule. 4/5, 3/5.

## Details

Reported Dec 13.

## Sources

- [Search smuggling](https://www.danshapiro.com/blog/2026/12/search-smuggling/)
