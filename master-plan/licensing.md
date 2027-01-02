# Licensing and ownership

Decided 11 November 2026.

Copyright belongs to **Alexey Tkachenko**. This document records the licensing policy from the
[memorandum][memorandum] for Nomisma components and their distributed products.

The handbook itself is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)][cc-by], except where otherwise
noted; see its [license text][license]. The software repositories described here retain their
own licenses under the policy below.

## Licensing hierarchy

| Tier | Components | Distribution license |
| --- | --- | --- |
| General low-level building blocks | Common types, composition, configuration, ordinary logging, general core integration and shared toolchain infrastructure | **MIT**, the default for the core layer and `cmake_template` |
| Domain knowledge | Repositories containing reusable domain models, workflows or domain-specific integration | **Sustainable Use License 1.0**, as source-available software |
| Distinctive know-how | Components whose implementation embodies know-how retained privately, including `trace_logger` | **Proprietary** |

Architectural placement and licensing are separate decisions. `trace_logger` remains a core
component and is explicitly proprietary. Membership in `nom_core` does not determine a
component's license; neither does being outside that facade.

## Repository license register

These are the selected **distribution licenses** used in the repository descriptions throughout
this master plan. Published revisions and existing checkouts retain the licenses recorded in
their own notices until explicitly updated; changing this register does not relicense them.

| Repository or planned component | Distribution license | Scope |
| --- | --- | --- |
| [cmake_template][cmake-template] | **MIT** | Shared development and build tooling |
| [base][base] | **MIT** | Common definitions and utilities |
| [assembly][assembly] | **MIT** | Composition, relay and delegates |
| [json_config][json-config] | **MIT** | JSON configuration framework |
| [spd_logger][spd-logger] | **MIT** | General-purpose application logging |
| [Planned performance measurement framework][performance] | **MIT** | General core measurement facilities; repository and API remain to be defined |
| [nom_core][nom-core] | **MIT** | Core facade and reusable core integration |
| [toml_config][toml-config] | **MIT** | TOML configuration framework; outside `nom_core` |
| [yaml_config][yaml-config] | **MIT** | YAML configuration framework; outside `nom_core` |
| [app][app] | **MIT** | Application configuration and lifecycle control |
| [asio_comm][asio-comm] | **Sustainable Use License 1.0** | Communication components and exchange-connectivity integration |
| [md][md] | **Sustainable Use License 1.0** | Raw market-data events and indexed recordings |
| [market][market] | **Sustainable Use License 1.0** | Instruments, prices, quantities and decimal helpers |
| [sim_core][sim-core] | **Sustainable Use License 1.0** | Simulation clock, scheduler, timers and lifecycle events |
| [feed_handler][feed-handler] | **Sustainable Use License 1.0** | Live feeds, replay and order books |
| Planned `nom_services` | **Sustainable Use License 1.0** | Shared runtime and component integration; repository not yet created |
| [md_capture][md-capture] | **Sustainable Use License 1.0** | Market-data capture workflows and domain policy |
| [simulator][simulator] | **Sustainable Use License 1.0** | Application-layer demo of market-data replay and paper trading |
| [order_exec][order-exec] | **Proprietary** | Order execution and tracking |
| [trace_logger][trace-logger] | **Proprietary** | High-performance logging know-how; outside `nom_core` |
| [Planned simulation platform][applications] | **Proprietary** | Trading workflows in a controlled simulation environment; repository not yet defined |
| [Planned live trading platform][applications] | **Proprietary** | Live market data, strategy decisions and order execution; repository not yet defined |
| [Planned backtester][applications] | **Proprietary** | Historical strategy evaluation and analysis; repository not yet defined |

Future repositories need their own entry under this hierarchy. Unnamed future facilities do
not yet have a repository-level license assignment.

## MIT distributions

MIT is the chosen open-source license. It permits broad reuse, modification and distribution,
including commercial use, subject to retaining the required copyright and permission notices.
Use the [MIT license text][mit] with Alexey Tkachenko as the copyright holder for
Nomisma-owned code.

## Sustainable Use License 1.0 distributions

Use the [Sustainable Use License, Version 1.0][sul] for the selected domain-knowledge
components. Its terms permit internal business use and non-commercial or personal use; providing
the software to others is limited to free, non-commercial distribution, with notice and
modification requirements. The full license text governs the permissions and restrictions.

Describe this tier as **source available**. Its restrictions on use distinguish it from an
open-source license, as explained in the [license author's documentation][sul-faq].
Nomisma's repository scope and copyright notices must identify its own components and holder;
the reference project's product-specific enterprise exclusions do not define Nomisma's scope.

## Development repositories and delivered products

Private development repositories can retain proprietary tooling, internal documentation,
experiments and other material beyond the distributed product. A product release selects its
contents and includes the chosen MIT, SUL 1.0 or proprietary terms. Public visibility alone does
not identify which license applies.

This plan records the decisions; it does not replace existing repository `LICENSE` files or
relicense published revisions. When preparing a distribution, align its license text, source
notices and package metadata with the selected tier. Preserve the licenses and notices of
third-party dependencies; a facade does not replace its dependencies' terms.

The [packaging plan][packaging] covers source, native and Python delivery formats. The license
choice applies to the distributed component across those formats.

## Shared toolchain licensing

`cmake_template` and its shared kit use **MIT**. One template serves MIT, SUL 1.0 and
proprietary projects. Copied toolchain and scaffold material retains its MIT notices, while
each repository selects the terms for its own new code. Repository visibility is independent
of that choice.

Initialization makes the project license an explicit choice. Synchronization updates shared
infrastructure and its MIT notice while preserving the project's license selection and
repository-owned files. Generators and checks use the project selection; distributions retain
the notices required by the material they include. The [creation guide][license-selection]
documents the process and local validation without creating hosted test repositories.

Adopting the MIT kit does not automatically relicense older template revisions, existing
consumer code or third-party dependencies. Those notices and any intended migrations must be
reviewed explicitly.

## Open distribution decisions

- **General runtime components versus domain knowledge.** `asio_comm` and planned `nom_services`
  currently select SUL 1.0, but their transport and lifecycle facilities also fit the broad
  description of reusable low-level infrastructure. The plan needs a more precise boundary
  between MIT infrastructure and SUL domain integration, including whether a distribution
  separates those parts. The repository selections above remain in place pending that decision.

[memorandum]: ../memorandum.md
[cc-by]: https://creativecommons.org/licenses/by/4.0/
[license]: ../LICENSE
[cmake-template]: toolchain-layer.md#current-implementation-cmake_template
[base]: core-layer.md#4-base-common-definitions
[assembly]: core-layer.md#5-assembly--integration-framework
[json-config]: core-layer.md#json_config
[spd-logger]: core-layer.md#spd_logger
[performance]: core-layer.md#8-performance-measurement-framework
[nom-core]: core-layer.md#nom_core-facade
[toml-config]: core-layer.md#toml_config
[yaml-config]: core-layer.md#yaml_config
[app]: component-layer.md#application-lifecycle-app
[asio-comm]: component-layer.md#communication-asio_comm
[md]: component-layer.md#market-data-recording-md
[market]: component-layer.md#market-model-market
[sim-core]: component-layer.md#simulation-time-sim_core
[feed-handler]: component-layer.md#feed-handling-feed_handler
[order-exec]: component-layer.md#order-execution-order_exec
[md-capture]: application-layer.md#market-data-capture
[simulator]: application-layer.md#simulator-demo
[trace-logger]: core-layer.md#trace_logger
[applications]: application-layer.md#applications-and-current-status
[mit]: https://opensource.org/license/mit
[sul]: https://github.com/n8n-io/n8n/blob/master/LICENSE.md#sustainable-use-license
[sul-faq]: https://github.com/n8n-io/n8n-docs/blob/main/docs/n8n-community-license/README.md#is-n8n-open-source
[packaging]: wip/packaging.md
[license-selection]: https://github.com/nomisma-labs/cmake_template/blob/master/docs/kit/new_repo.md#licensing
