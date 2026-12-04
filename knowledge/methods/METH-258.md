# METH-258: DocSEAM: stop page breaks from cutting tables in half

## Summary

Document AI models read each PDF page alone. A table or paragraph that runs onto the next page gets broken, and answers drop when breaks land inside tables. DocSEAM (arXiv 2611.34420) is a small add-on that lets each page "see" the page before and after it. On their parsing test, text cut by a page break was read much better (error 0.341→0.172), and split tables improved (TEDS 55.8→62.9).

## Details

Reported Dec 1. Repo: mossbee/DocSEAM, created 2026-11-26, 23 stars, no clear license. It is a 9B research model. Next step: read only; use the idea, not the code, for now. For: devs. See also PIPE-046 and EVAL-054.

## Sources

- [DocSEAM](https://arxiv.org/abs/2611.34420)
- [mossbee/DocSEAM (use the idea, not the code)](https://github.com/mossbee/DocSEAM)
