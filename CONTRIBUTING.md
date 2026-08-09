# Contributing to OpenMatAI

Thank you for helping build a trustworthy AI-materials ecosystem. Contributions can add a resource, correct metadata, improve documentation, propose a benchmark, improve an interoperability specification, or help review an existing record.

## Before contributing

- Confirm that the resource is publicly accessible or that you have permission to describe it.
- Preserve the upstream creator, maintainer, license, version, and citation.
- Do not commit credentials, private data, unpublished proprietary data, model weights with unclear rights, or executable files that have not been reviewed.
- Prefer a link to the authoritative upstream source over a copied artifact.

## Contribution paths

Use the corresponding MaterialsAtlas entry point when available: [Open Resources](https://materialsatlas.org/research/open-resources) for resource records, [Open Problems](https://materialsatlas.org/research/open-problems) for community-defined research needs, and [Benchmark Competitions](https://materialsatlas.org/competitions?category=benchmarks) for assessments and challenges.

- **Dataset:** [`contribute/datasets.md`](contribute/datasets.md)
- **Model:** [`contribute/models.md`](contribute/models.md)
- **Algorithm or software:** [`contribute/algorithms.md`](contribute/algorithms.md)
- **Workflow or pipeline:** [`contribute/workflows.md`](contribute/workflows.md)
- **Benchmark or challenge:** [`contribute/benchmarks.md`](contribute/benchmarks.md)
- **Paper, database, or documentation:** [`contribute/references.md`](contribute/references.md)
- **Web API or MCP integration:** [`contribute/apis-and-agents.md`](contribute/apis-and-agents.md)
- **Review and quality assurance:** [`contribute/review.md`](contribute/review.md)

## Pull requests and issues

For a small correction, open a pull request that explains the change and cites its source. For a new resource, use the relevant guide and include all required metadata. For a proposal that needs discussion, open an issue before implementing a large change.

Maintainers may request clarification, mark a record as provisional, defer publication, or decline a record that lacks provenance, licensing information, or a responsible maintainer. A declined record may be resubmitted after the missing information is resolved.

## Review lifecycle

Records normally move through these states:

`proposed` → `metadata-review` → `license-review` → `scientific-review` → `published`

Executable resources may also require `security-review` and `integration-review`. A published record can be marked `needs-update`, `deprecated`, or `withdrawn` without deleting the historical contribution record.

## Attribution

Contributors should receive credit for substantive curation, review, documentation, integration, and maintenance. Please include ORCID, institutional affiliation, or a preferred public name only if you wish to make that information public.
