# OpenMatAI

## An open-source ecosystem for AI-enabled materials discovery

OpenMatAI is a community repository for discovering, describing, integrating, assessing, and reusing open-source resources for materials science. It connects materials scientists, AI and computer-science researchers, software developers, educators, national laboratories, and industry around reusable datasets, models, algorithms, benchmarks, workflows, and scientific references.

The repository is inspired by community resource catalogs such as [OpenConstruction-Datasets](https://github.com/ruoxinx/OpenConstruction-Datasets), while addressing the data, structure, physical-units, provenance, reproducibility, and validation requirements of AI for materials.

## What this repository contains

- Contribution specifications for datasets, models, algorithms, workflows, benchmarks, and references.
- Metadata templates and review guidance for making resources findable and reusable.
- Interoperability guidance for Web APIs and MCP-compatible agent access.
- Links to authoritative upstream repositories, archives, publications, and maintainers.
- Community standards for provenance, licensing, attribution, scientific validation, and responsible reuse.

The initial repository is deliberately lightweight. It does not copy or redistribute third-party datasets, model weights, source code, or proprietary software without permission. Contributors normally submit metadata, documentation, and links to authoritative sources; upstream creators retain control of their original releases and licenses.

## Relationship to MaterialsAtlas.org

[MaterialsAtlas.org](https://materialsatlas.org/) is the operational materials-informatics platform associated with this effort. It provides ready-to-use applications and pipelines, resource discovery, challenges, open problems, research exchange, and community-facing tools for translating open research products into usable materials workflows.

MaterialsAtlas itself is a hosted platform and is not being represented as open-source software by this repository. OpenMatAI is the openly licensed ecosystem-content and community-coordination layer around external open-source materials-AI products.

| Layer | Role |
| --- | --- |
| Open-source upstream projects | Create and maintain datasets, models, code, benchmarks, and workflows |
| OpenMatAI repository | Define metadata, contribution, review, interoperability, and attribution practices |
| MaterialsAtlas.org | Integrate selected resources into accessible applications and community activities |

## Resource categories

| Category | Examples of contributions |
| --- | --- |
| Datasets | Crystal structures, compositions, calculated properties, experimental measurements, synthesis records, microscopy, spectroscopy, and simulation data |
| Models | Property-prediction models, generative models, foundation models, surrogate models, and uncertainty estimators |
| Algorithms and software | Featurizers, graph models, structure representations, optimization methods, simulation tools, and analysis packages |
| Workflows | Reproducible screening, relaxation, phonon, phase-stability, synthesis, inverse-design, and validation pipelines |
| Benchmarks | Tasks, splits, metrics, baselines, challenge protocols, prospective tests, and reproducibility artifacts |
| References | Papers, preprints, databases, standards, tutorials, and authoritative project documentation |

## Getting started

1. Browse the [MaterialsAtlas Open Resources page](https://materialsatlas.org/research/open-resources) and the contribution guides in [`contribute/`](contribute/).
2. Select the resource type that best describes your contribution.
3. Prepare the metadata and provenance information requested in the relevant guide.
4. Open an issue or pull request with the contribution. Do not upload material that you do not have permission to share.
5. Respond to reviewer questions and update the record when the upstream resource changes.

MaterialsAtlas entry points: [Open Resources](https://materialsatlas.org/research/open-resources), [Open Problems](https://materialsatlas.org/research/open-problems), and [Benchmark Competitions](https://materialsatlas.org/competitions?category=benchmarks).

## Community standards

Contributions should be attributable, reproducible where practical, scientifically interpretable, and clear about limitations. Resource records must distinguish verified facts from contributor claims. Performance results should identify data splits, units, computational settings, uncertainty, and intended use. Higher-risk executable resources require additional dependency, security, and isolation information.

OpenMatAI supports human users, conventional software workflows, and controlled AI-agent access. API or MCP integrations must expose only documented capabilities, use scoped authorization, preserve provenance, and require human approval for consequential actions.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and the [contribution guides](contribute/README.md). Contributions may be made through a pull request, an issue, or a discussion with the maintainers. We welcome corrections to existing records, new resources, benchmark proposals, documentation, and review assistance.

## Citation

If you use the OpenMatAI ecosystem documentation or MaterialsAtlas platform in scholarly work, please cite:

> Hu, J. et al. “MaterialsAtlas.org: a materials informatics web app platform for materials discovery and survey of state-of-the-art.” *npj Computational Materials* 8, 65 (2022). [https://doi.org/10.1038/s41524-022-00750-6](https://doi.org/10.1038/s41524-022-00750-6)

The machine-readable citation is available in [`CITATION.cff`](CITATION.cff).

## License and third-party content

The repository documentation and original specifications are released under the GNU General Public License v3.0, as indicated by [`LICENSE`](LICENSE), unless a file states otherwise. Third-party resources remain under their original licenses. A metadata record or link in this repository does not grant permission to download, redistribute, modify, or commercially use the upstream resource.

## Contact

Please use GitHub Issues and Discussions for public questions, corrections, and proposals. For platform-specific questions, visit [MaterialsAtlas.org](https://materialsatlas.org/).
