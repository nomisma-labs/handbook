# Nomisma Labs handbook

The handbook records the purpose, architecture, development conventions, and plans for Nomisma:
a software workshop for building trading systems from reusable components.

Start here:

- [Statement of intent][memorandum]: purpose, development approach, and key decisions.
- [Layers and integration boundaries][layers]: responsibilities and dependencies.
- Layer plans: [toolchain][toolchain], [core][core], [components][components],
  [applications][applications], and [services][services].
- [Licensing and ownership][licensing]: the component licensing policy.
- [Packaging and distribution][packaging]: planned delivery formats and workflows.
- [Reviewing and editing documentation][documentation-review] covers proofreading,
  factual corrections, links and approval boundaries.

Detailed APIs, dependency pins, release histories, and validation results live in the component
repositories linked from these documents.

## License

Copyright (c) 2026 Alexey Tkachenko.

Except where otherwise noted, this handbook is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)][cc-by]. See [LICENSE][license] for
the full terms. The software repositories described here retain their own licenses.

[memorandum]: memorandum.md
[layers]: master-plan/layers.md
[toolchain]: master-plan/toolchain-layer.md
[core]: master-plan/core-layer.md
[components]: master-plan/component-layer.md
[applications]: master-plan/application-layer.md
[services]: master-plan/service-layer.md
[licensing]: master-plan/licensing.md
[packaging]: master-plan/wip/packaging.md
[documentation-review]: documentation-review.md
[cc-by]: https://creativecommons.org/licenses/by/4.0/
[license]: LICENSE
