# Contributing

Thanks for your interest in the FI Tech model cards repository. This is primarily a documentation repository — we publish model cards for transparency, not the model weights themselves.

## What you can contribute

1. **Corrections** — typos, broken links, ambiguous metric definitions. Open a PR directly.
2. **Clarifications** — if a section is unclear or missing context that would help auditors, open an issue.
3. **Methodology questions** — use the [model card question](./.github/ISSUE_TEMPLATE/model_card_question.md) issue template.

## What we cannot accept

- Pull requests modifying reported metrics. Numbers come from internal eval pipelines and are signed off by the FI Tech research team. If you believe a metric is wrong, open an issue with reproduction details.
- Requests to publish raw training data. Our datasets contain footage from active industrial sites under contractual confidentiality and are subject to Saudi PDPL data-handling rules.

## Requesting evaluation access

Independent researchers, customer security teams, and academic partners can request weight access for evaluation under NDA:

1. Email `research@fitechco.com` with affiliation, intended use, and timeline.
2. We respond within 5 business days with an NDA template.
3. After signature, you receive scoped access to a private Hugging Face mirror with weights, evaluation scripts, and a small held-out validation set.

## Code of conduct

Be respectful. We moderate issues and PRs. Spam, vendor pitches, and off-topic content are closed without comment.
