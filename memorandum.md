# Nomisma Labs - Statement of Intent

1. **Purpose.** Nomisma Labs is a development space for a new generation of trading
   platforms. The goal is to build a software workshop: reusable components, tools, and
   practices for constructing a family of trading systems that meet different business and
   technical requirements.

2. **Relation to other trading platforms.** The Nomisma platform is inspired by experience with
   an earlier crypto trading platform, Napoleon. Nomisma does not reuse its source code.

3. **System composition.** Each reusable component is developed in a separate repository,
   with its boundaries shaped by the needs of future systems. Each trading system will have a
   repository that brings together the components required for its use case. For example, an HFT
   system may require a dedicated performance testing framework, while a mid-frequency system
   may not. Separate component repositories support different combinations, access rights,
   licenses, and release cycles without keeping all projects in one monorepo.

4. **Development and visibility.** Work is organized in private repositories using shared
   conventions, developer and agent tooling, automated tests and CI/CD. Each repository
   maintains its implementation and technical documentation; cross-repository plans and
   decisions live in this handbook. A repository may become public once it reaches maturity, at
   its author's discretion.

5. **Dependencies.** Repositories depend on one another through Git submodules and explicit
   build-system dependencies. Components reuse common facilities, such as configuration and
   logging, through these dependencies. The [layer plans][layers] describe the dependency
   structure and ownership boundaries.

6. **Packaging and distribution.** See the [dedicated plan][packaging] for delivery formats and
   distribution workflows.

## Decisions

- **Copyright:** copyright belongs to Alexey Tkachenko.
- **License:** MIT for general low-level components, including the core libraries and shared
  `cmake_template` toolchain; Sustainable Use License 1.0 for repositories containing
  more domain knowledge; proprietary for distinctive know-how retained privately for
  future commercial products. Each distributed repository records its terms in `LICENSE`;
  see [licensing.md][licensing].
- **SPDX:** copyright notices identify Alexey Tkachenko. Source license identifiers
  must match the actual license of the repository or distribution. Existing proprietary
  development sources use `SPDX-FileCopyrightText: 2026 Alexey Tkachenko` and
  `SPDX-License-Identifier: LicenseRef-Nomisma-Labs-Proprietary`; MIT distributions use
  `SPDX-License-Identifier: MIT`. SUL distributions must identify and include the selected
  Sustainable Use License 1.0 text.
- **Hosting:** GitHub organization, private repositories by default, GitHub Actions for CI/CD;
  start on the Free plan.
- **Language:** module-first C++, using the standard supported by the validated template
  toolchain. Adopt newer standards after validating the required compiler and library support.
  Use `nom` as the root namespace, component namespaces where useful, and standard-library-style
  `snake_case` naming.

## Architecture directory

See [Layers and integration boundaries][layers] for dependency direction and ownership of shared
configuration adapters and application components.

The handbook records component roles, architectural boundaries, licensing decisions and planned
work. Exact dependency pins, toolchain versions, release histories and detailed validation
results belong in the component repositories. Link to those sources instead of duplicating their
current versions here.

| Layer | Responsibility | Components |
| --- | --- | --- |
| [Toolchain layer][toolchain] | Development, build, validation and delivery infrastructure for all code layers | `cmake_template` (**MIT**); the layer name is independent of its implementation. |
| [Core layer][core] | Common definitions, composition, configuration, logging, adapters and planned performance measurement | `nom_core` integrates `base`, `assembly`, `json_config` and `spd_logger` (**all MIT**); `toml_config` and `yaml_config` (**MIT**), `trace_logger` (**Proprietary**) and planned performance measurement (**MIT**) remain outside the facade. |
| [Component layer][components] | Application control, connectivity, recording, market data, simulation time and order execution | `app` (**MIT**), `asio_comm`, `md`, `market`, `feed_handler` and `sim_core` (**SUL 1.0**). `order_exec` (**Proprietary**) is in development. `nom_services` (**SUL 1.0**) and multithreading facilities are planned. |
| [Application layer][applications] | Operational workflows composed from components | `md_capture` and the `simulator` demo (**SUL 1.0**). The planned simulation platform, live trading platform and backtester are **Proprietary**. |
| [Service layer][services] | Apps running in infra and providing services via API | A proposed market-data service would make recorded data available for download or replay. |

The labels identify selected distribution licenses; SUL 1.0 means Sustainable Use License 1.0
and is source available. Published revisions and existing checkouts retain their recorded
notices until explicitly updated. Licensing follows each component's intended
distribution and knowledge content, independently of its architectural layer. See the
[repository license register][license-register].

[layers]: master-plan/layers.md
[packaging]: master-plan/wip/packaging.md
[licensing]: master-plan/licensing.md
[toolchain]: master-plan/toolchain-layer.md
[core]: master-plan/core-layer.md
[components]: master-plan/component-layer.md
[applications]: master-plan/application-layer.md
[services]: master-plan/service-layer.md
[license-register]: master-plan/licensing.md#repository-license-register
