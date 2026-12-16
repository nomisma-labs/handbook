# Layers and integration boundaries

Nomisma separates development tooling, core libraries, reusable runtime components,
applications, and services. Each layer owns its components and the integration needed to use them together.
This document records the ownership boundaries; the roadmaps cover the
[toolchain][toolchain], [core][core], [component][components],
[application][applications], and [service][services] layers.
Layer names describe responsibilities independently
of the repositories that implement them. The [licensing plan][licensing] defines MIT,
Sustainable Use License 1.0 and proprietary distribution independently of those boundaries.
License labels below refer to selected distribution terms. Published revisions and existing
checkouts retain their recorded notices until explicitly updated.

## Layer dependencies

Thin solid arrows show **direct repository dependencies** between code layers. Dashed arrows show
**tooling support**, such as repository setup, builds and validation. The thick arrow shows
which application the proposed service operates. The diagram includes
planned execution, multithreading, and simulation facilities.

```mermaid
flowchart TD
    services["Service layer<br/>(e.g. MD service)"]
    apps["Application layer<br/>MD capture<br/>Planned: simulation platform, live trading, backtester"]
    components["Component layer<br/>Communication, execution and multithreading<br/>Timers, simulation and application control"]
    core["Core layer<br/>base, assembly, configuration and logging<br/>Planned: performance measurement<br/>Facade: nom_core"]
    toolchain["Toolchain layer<br/>Development, build and delivery infrastructure<br/>Currently cmake_template"]
    services ==>|operates| apps
    apps --> components
    components --> core
    toolchain -. "tooling support" .-> core
    toolchain -. "tooling support" .-> components
    toolchain -. "tooling support" .-> apps
```

| Layer | Owns | Examples |
| --- | --- | --- |
| Toolchain | Repository setup, build and test infrastructure, development conventions, packaging, and shared-tool updates | `cmake_template` (**MIT**) and its synchronized kit |
| Core | Common definitions, component composition, configuration, logging, adapters and planned performance measurement | `base`, `assembly` and `nom_core` (**MIT**); planned shared logger-configuration mapping |
| Component | Reusable runtime facilities provided to applications and integration between those facilities | `asio_comm` and planned `nom_services` (**SUL 1.0**); timers, execution, multithreading, simulation and application control |
| Application | Selection and composition of components, domain behavior, configuration values, and operational policy | `md_capture` (**SUL 1.0**); planned simulation platform, live trading platform and backtester (**all Proprietary**) |
| Service | Apps running in infra and providing services via API | [Proposed market-data service][md-service] |

The repository dependency chain is **Application -> Component -> Core**. Applications obtain core
components transitively through their component-layer dependencies. Core does not depend on
component-layer implementations or execution backends. Execution contracts, simulation engines and
schedulers belong to the component layer. Application-level simulation platforms compose these
components into trading workflows and own the scenarios and interpretation of results.

The toolchain layer supports all three code layers. `cmake_template` currently supplies this
infrastructure through the copied and synchronized kit; it is not a runtime dependency. The
layer can retain its name if that repository is replaced, split, or supplemented later.

## Repository layout

Repositories remain independent. A repository can contain components from more than one layer;
responsibilities and dependencies determine placement.

Inside every repository, reusable library sources belong in `src/<component>/`, regardless of
their architectural layer. Applications remain in `apps/<exchange>/<app>/` or `apps/<app>/`.
Documentation stays in `docs/<repo>/` and tools in `tools/<repo>/`, with no extra layer directories.

## Core integration

`nom_core` (**MIT**) is the facade for a compatible selection of core components. Component
libraries retain their own repositories and APIs; they do not depend back on the facade.
Reusable adapters between composition, configuration and logging belong in the core layer,
with shared integration planned in `nom_core`.

Configuration and logging illustrate the ownership boundary:

| Responsibility | Owner |
| --- | --- |
| Common configuration value types | `base` (**MIT**) |
| A component's configuration structure, defaults and validation | The component itself, such as `spd_logger` (**MIT**) |
| Format-specific loading and mapping mechanisms | `json_config`, `toml_config` and `yaml_config` (**all MIT**) |
| Adapters connecting component types to a configuration framework | Core integration, planned in `nom_core` (**MIT**) |
| Selected configuration values and startup policy | The application |

This separation keeps components independent of a particular configuration format while
allowing applications to reuse their integration. The [core plan][core] records
facade membership, component status and planned adapters.

## Components supplied to applications

Reusable execution, scheduling, thread management and lifecycle mechanisms belong in the
component layer. Shared runtime integration is planned in `nom_services` (**SUL 1.0**).
Core composition connects components; it does not own execution or application policy.

Applications select and configure components, define domain workflows, and decide what counts
as readiness, completion or failure. Component mechanisms support those decisions without
embedding application-specific rules. The [component plan][components] and
[application plan][applications] record the components and planned work; concrete APIs
and runtime behavior belong in the component repositories.

[toolchain]: toolchain-layer.md
[core]: core-layer.md
[components]: component-layer.md
[applications]: application-layer.md
[services]: service-layer.md
[licensing]: licensing.md
[md-service]: service-layer.md#proposed-market-data-service
