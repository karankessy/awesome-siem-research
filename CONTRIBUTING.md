# Contributing

This is a reading list for people building or evaluating SIEM/SOC systems. Additions should help someone understand or measure a system, not advertise one.

## What belongs here

- Peer-reviewed papers, preprints, systematic reviews, and technical reports.
- Foundational systems papers from adjacent fields (streaming, storage, IR, graph analytics, forensics, HCI) when they explain a design constraint that SIEM engineering inherits.
- Dataset and benchmark papers, especially ones that critique evaluation methodology.

## What does not

- Vendor documentation, marketing material, product comparisons, and certification content.
- Blog posts, unless they contain original measurements that are not published elsewhere.
- Papers added only because they contain the keyword "SIEM".

## How to add a paper

1. Put it under the topic that matches its **contribution**, not its abstract's keywords. A paper about log parsing that mentions LLMs belongs under parsing.
2. One line on why it is worth reading: the specific thing a reader gets from it. Not a summary of the abstract.
3. Prefer a stable link (DOI or arXiv/alphaXiv abs page) over a PDF mirror.
4. Keep the entry format consistent:

```markdown
- [Title](link) — what a reader gets from it.
```

5. Listing a paper under more than one topic is fine when it genuinely covers both. Keep the one-line description identical or omit it on the secondary listing.

## Corrections

Link rot, wrong versions, misattributed venues, and miscategorized entries are all worth a PR. So is arguing that a paper's claims do not hold up — open an issue with the specific evaluation problem rather than removing the entry unilaterally.

## Style

Plain descriptive prose. No superlatives, no rankings, no "must-read". The reader decides what is essential for their problem.
