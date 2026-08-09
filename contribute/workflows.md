# Contributing a workflow or pipeline

MaterialsAtlas entry point: [Open Resources](https://materialsatlas.org/research/open-resources).

Workflows connect resources into a reproducible process such as screening, relaxation, phonon calculation, phase-stability analysis, synthesis planning, or inverse design.

## Required metadata

- Name, purpose, maintainers, repository, and version.
- Scientific question, material scope, inputs, outputs, units, and stopping criteria.
- Ordered stages and the dataset, model, code, or service used at each stage.
- Environment, container, scheduler, hardware, runtime, and approximate cost.
- Configuration files, example input/output, provenance, failure handling, and validation evidence.
- Known limitations, intended and prohibited uses, and license compatibility.

Preserve exact input and output identifiers, model versions, code commits, simulation settings, random seeds, and filters. A workflow should fail clearly when units, metadata, or dependencies are missing.
