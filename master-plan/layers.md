# Layers and integration boundaries

Nomisma separates development tooling, core libraries, reusable runtime components,
applications, and services. Each layer owns its components and the integration needed to
use them together. This document records the ownership boundaries; the roadmaps cover the
[toolchain][toolchain], [core][core], [component][components], [application][applications],
and [service][services] layers. Layer names describe responsibilities independently of the
repositories that implement them. The [licensing plan][licensing] defines MIT, Sustainable Use
License 1.0 and proprietary distribution independently of those boundaries. License labels below
refer to selected distribution terms. Published revisions and existing checkouts retain their
recorded notices until explicitly updated.

## Layer dependencies

Thin solid arrows show **direct repository dependencies** between code layers. Dashed arrows
show **tooling support**, such as repository setup, builds and validation. The thick arrow shows
which application the proposed service operates. The [repository diagram][dependencies]
shows how the current applications and components fit together.

```mermaid
flowchart TD
    services["Service layer<br/>(e.g. MD service)"]
    apps["Application layer<br/>MD capture and simulator demo<br/>Planned: simulation platform, live trading, backtester"]
    components["Component layer<br/>Communication, application control and recording<br/>Market model, feeds, simulation time and order execution"]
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
| Core | Common definitions, component composition, configuration, logging, adapters and planned performance measurement | `nom_core` integrates `base`, `assembly`, `json_config` and `spd_logger` (**MIT**). |
| Component | Reusable runtime facilities and domain models | `app` (**MIT**), `asio_comm`, `md`, `market`, `feed_handler` and `sim_core` (**SUL 1.0**), and `order_exec` (**Proprietary**, in development). |
| Application | Selection and composition of components, domain behavior, configuration values, and operational policy | `md_capture` and the `simulator` demo (**SUL 1.0**). The planned simulation platform, live trading platform and backtester are **Proprietary**. |
| Service | Apps running in infra and providing services via API | [Proposed market-data service][md-service] |

The repository dependency chain is **Application -> Component -> Core**. Applications obtain
core components transitively through their component-layer dependencies. Core does not depend on
component-layer implementations or execution backends. Reusable execution contracts, simulation
engines and schedulers belong to the component layer. The [simulator demo][demo] uses
`feed_handler` for replay and its dependency `sim_core` for simulation time. The demo
owns the trading strategy and the simulated exchange.

The toolchain layer supports all three code layers. `cmake_template` currently supplies this
infrastructure through the copied and synchronized kit; it is not a runtime dependency. The
layer can retain its name if that repository is replaced, split, or supplemented later.

## Repository layout

Repositories remain independent. A repository can contain components from more than one layer;
responsibilities and dependencies determine placement.

Inside every repository, reusable library sources belong in `src/<component>/`, regardless of
their architectural layer. Applications remain in `apps/<exchange>/<app>/` or `apps/<app>/`.
Documentation stays in `docs/<repo>/` and tools in `tools/<repo>/`, with no extra
layer directories.

## Core integration

The [`nom_core` facade][facade] re-exports the selected core modules and maps JSON
configuration to the logger's C++ types. Each library retains its own repository and API
and can be used independently of the facade.

Configuration and logging illustrate the ownership boundary:

| Responsibility | Owner |
| --- | --- |
| Common configuration value types | `base` (**MIT**) |
| A component's configuration structure, defaults and validation | The component itself, such as `spd_logger` (**MIT**) |
| Format-specific loading and mapping mechanisms | `json_config`, `toml_config` and `yaml_config` (**all MIT**) |
| JSON mapping for logger configuration | `nom_core` (**MIT**) |
| Selected configuration values and startup policy | The application |

This separation keeps components independent of a particular configuration format while allowing
applications to reuse their integration. The [core plan][core] records facade membership
and component status.

## Components supplied to applications

Reusable execution, scheduling, thread management and lifecycle mechanisms belong in the
component layer. Shared runtime integration is planned in `nom_services` (**SUL 1.0**). Core
composition connects components; it does not own execution or application policy.

Applications select and configure components, define domain workflows, and decide what
counts as readiness, completion or failure. Component mechanisms support those decisions
without embedding application-specific rules. The [component plan][components] and
[application plan][applications] record the components and planned work; concrete APIs
and runtime behavior belong in the component repositories.

[toolchain]: toolchain-layer.md
[core]: core-layer.md
[facade]: core-layer.md#nom_core-facade
[components]: component-layer.md
[dependencies]: component-layer.md#repository-dependencies
[applications]: application-layer.md
[demo]: application-layer.md#simulator-demo
[services]: service-layer.md
[licensing]: licensing.md
[md-service]: service-layer.md#proposed-market-data-service
