# Contributing a model

MaterialsAtlas entry point: [Open Resources](https://materialsatlas.org/research/open-resources).

Model records should make clear what the model predicts or generates, what data and representations it requires, and where its results are credible.

## Required metadata

- Model and repository URL, release, authors, maintainers, code license, and weight license.
- Task, target property, material domain, intended use, and out-of-scope use.
- Input representation, structure format, units, normalization, and preprocessing.
- Output schema, units, uncertainty information, and failure or abstention behavior.
- Training-data provenance, scale, splits, and leakage or similarity issues.
- Evaluation datasets, metrics, baselines, computational settings, and reproducibility evidence.
- Dependencies, runtime, hardware, serialization format, installation, publication, and citation.

State what has not been tested. Distinguish calculated from experimental targets, interpolation from extrapolation, and predictive accuracy from scientific usefulness. Prefer documented formats, pinned dependencies, checksums, and isolated inference; integration requires a separate technical and security review.
