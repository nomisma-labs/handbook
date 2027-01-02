# Core layer: Common types, composition, configuration, logging and performance measurement

Updated 2 January 2027.

Component repositories own dependency pins, release history, detailed APIs and validation
records. This document describes their roles and integration boundaries.

The [memorandum][memorandum] records intent and platform decisions. This roadmap tracks
component status and remaining work; operational guidance lives in the component repos.
The [layer overview][layers] defines ownership and integration boundaries. Build infrastructure
belongs to the separate [toolchain layer][toolchain].

## 1. Components and current status

The table distinguishes facade membership, independently developed components and planned work.

| Repository | Distribution license | Role | Current work |
|---|---|---|---|
| [nom_core][nom-core] | MIT | Facade for the selected core components | Re-exports the modules from `base`, `assembly`, `json_config` and `spd_logger` and maps JSON logger configuration. |
| [base][base] | MIT | Common definitions shared by core libraries | Included in `nom_core`; owns common utilities and format-independent configuration types. |
| [assembly][assembly] | MIT | Integration framework: Node/context composition, bidirectional relay and callable delegates | Included in `nom_core`. |
| [json_config][json-config] | MIT | Application configuration with JSON | Included in `nom_core`; consumes common types from `base`. |
| [spd_logger][spd-logger] | MIT | Synchronous, single-threaded application logger based on spdlog | Included in `nom_core`; C++ configuration uses `base`. |
| [toml_config][toml-config] | MIT | Application configuration with TOML | Outside `nom_core`. Implemented and released; uses common types from `base`. |
| [yaml_config][yaml-config] | MIT | Application configuration with YAML | Outside `nom_core`. Implemented and released; generation, loading and mapping use common types from `base` and fkYAML. |
| [trace_logger][trace-logger] | Proprietary | High-performance logging prototype | Outside `nom_core`. Under development; retains the `core/` source layout and an older kit. |
| Performance measurement framework | MIT (planned) | Reusable performance measurement for components and workflows | Planned; repository name, API and integration with `nom_core` remain to be defined. |

The [licensing policy][licensing] selects MIT for general core products, including the
configuration alternatives and the `nom_core` facade. `trace_logger` remains proprietary as
an explicit know-how exception. The existing MIT core repositories now record these terms
in their license notices; the performance measurement framework remains planned. Gray diagram
styling indicates absence from `nom_core`, independently of licensing.

Each trading system has a container repository that selects compatible component versions.
Repository creation, shared-kit updates and infrastructure experiments belong to the
[toolchain layer][toolchain]. `cmake_template` currently provides that tooling to all code
layers through copied and synchronized kit files.

### Library dependencies between repositories

Arrows point from a repository to the repository it depends on. `nom_core` is the facade for
its four associated repositories. Gray nodes are core components outside the current `nom_core`
bundle; the dashed border marks the planned performance measurement framework. This overview
shows only Nomisma dependencies; each repository section below adds its external dependencies.

```mermaid
flowchart TB
    core["nom_core<br/>Core facade"]
    core --> base["base"]
    core --> assembly["assembly"]
    core --> json["json_config"]
    core --> spd["spd_logger"]
    json --> base
    spd --> base
    toml["toml_config"] --> base
    yaml["yaml_config"] --> base
    trace["trace_logger"]
    perf["Performance measurement framework<br/>Planned"]

    classDef outside_core fill:#eeeeee,stroke:#999999,color:#666666
    classDef planned stroke-dasharray:5 5
    class toml,yaml,trace outside_core
    class perf planned
```

All three configuration frameworks depend on `base`. `assembly` remains independent of
configuration and logging. The two logger repositories have distinct APIs and maturity levels.
`toml_config`, `yaml_config` and `trace_logger` remain available independently.

### nom_core facade

**Distribution license: MIT.**

`nom_core` provides one repository dependency for consumers of its selected core components.
It declares all four pins before loading them through FetchContent, so shared dependencies
resolve to the selected versions. The component repositories retain their own APIs and do
not depend back on the facade. The template supplies the shared build mechanisms. An enclosing
project can override the facade's defaults by declaring the shared dependencies first. Exact
pins are recorded by the facade's Git submodules and build declarations.

Source and [installed package consumers][core-guide] link `nom::core` and import `nom.core`.
The module re-exports the public modules of the four libraries. Its `log_config` partition
maps JSON values to the configuration types defined by `spd_logger`, keeping the logger
independent of the configuration format. Each library still has its own CMake package.

In the local diagrams below, solid arrows show library dependencies and dashed arrows identify
tests, tooling, build setup or example-only use. Shared build tools (CMake, Ninja, compilers and
kit scripts) and the C++ standard library are omitted.

## 2. Conventions

Use `nom` as the root namespace, `nom_` for shared prefixes, and standard-library-style
`snake_case`. Template parameters use `PascalCase`; macros use UPPER_CASE. Module names and
namespace hierarchies are independent: `nom.assembly` exposes its API directly in `nom`.

Nomisma declarations live in native module interfaces and partitions; compiled definitions use
implementation units. Apps and tests import the library's primary module. Macros stay in
headers; third-party dependencies use a tested module wrapper or header boundary. The
shared kit now supports `import std;`; use the current module rules linked below for
implementation details.

The canonical [conventions][conventions] define naming, file layout, target names and
enforcement. The [module rules][modules] cover composition and dependency boundaries. Every
source file carries the SPDX comments from the memorandum.

## 3. Build and dependency rules

- Use the shared CMake kit and target-based dependencies. Tests and apps default to enabled
  only for a top-level project, so consuming a library does not build its development tools.
- Pin our libraries as Git submodules and integrate them through FetchContent. The system repo
  selects shared dependency versions and declares their pins before populating dependencies;
  consistent names let multiple dependency paths resolve to one instance.
- Pin third-party source dependencies to releases and integrate them case by case. Use
  `find_package` for system libraries. Local source overrides support co-development before
  updating a submodule pin.
- Support both source consumption and installed packages. Install module interface sources
  and required headers; consumers build their own compiler-specific BMIs.
- Keep shared infrastructure changes in `cmake_template`, then synchronize derived repos.
  Each repo records its template revision in `.template_ref`.

The [build guide][build] covers presets, dependency integration, installation and tooling. Use
`./bootstrap.sh` for fresh validation and preset build/test commands for incremental work.

Every repo starts versioned at `0.1.0`, follows Semantic Versioning, and keeps its version in
`project()`. Annotated `vX.Y.Z` tags identify releases on `master`; CI checks tag/version
agreement. The [release procedure][versioning] is maintained in the template.

## 4. Base: Common definitions

**Distribution license: MIT.**

```mermaid
flowchart LR
    base["base"]
    subgraph external["External"]
        boost["Boost.URL and Boost.Iostreams"]
        catch2["Catch2"]
    end
    base -- "URLs and gzip streams" --> boost
    base -. "tests" .-> catch2
```

`base` provides configuration types, enum and forced-inlining macros, and the `nom.util`
module. Link `nom::util` for URLs, home-prefix expansion, and plain or gzip file streams.
Consumers of configuration types import `nom.config_types` and link `nom::config_types` from
the `base` package. `json_config`, `toml_config` and `yaml_config` add mapping and loading for
their respective formats; `spd_logger` uses the types directly in C++ configuration objects.
See the [type guide][config-types].

With each new `base` release, update every repository that pins it, including consumers whose
source needs no changes. Release dependents in dependency order and advance their consumers
to those tags. Before finishing, verify that every recursive `external/base` pin in the
published releases resolves to the same commit as the new `base` tag.

## 5. Assembly : Integration Framework

**Distribution license: MIT.**

```mermaid
flowchart LR
    assembly["assembly"]
    subgraph external["External"]
        metal["Metal"]
        catch2["Catch2"]
    end
    assembly --> metal
    assembly -. "tests" .-> catch2
```

Assembly composes processing nodes at compile time. Relay passes requests forward and responses
back through matching handlers; context mixins contribute shared state and services. Delegates
connect runtime event sources to the static framework. Assembly custom traits configure node
policies and list the events without a final consumer, which the relay suppresses at the end of
each route. An exception escaping event processing is fatal by policy. Metal supplies the
typelist machinery inside the module; applications declare lists with `nom::type_list`.

Start with **[How to understand Assembly/Relay applications][assembly-guide]**: read the node
list, then identify context services, event handlers, trait choices, configuration reads, and
original event emitters.

Assembly is the first library created from the template and exercises template-heavy module
code. Review the [framework guide][framework] and [teaching tests][assembly-tests].

The repository includes the teaching suites `assembly`, `custom_traits`, `relay`,
`complex_relay` and `delegate`, plus source/package consumer checks. Validation records live
with the component.

## 6. App Config

The application configuration library has three format implementations:
[json_config][json-config] based on JSON, [toml_config][toml-config] based on TOML, and
[yaml_config][yaml-config] based on YAML. A project chooses one framework for its configuration.
All three use the common C++ types from `base` and closely follow the same language concepts,
tools and documentation structure. `nom_core` currently selects `json_config`; TOML and YAML
remain outside the facade. Assembly and both loggers remain independent of the configuration
implementations.

### json_config

**Distribution license: MIT.**

```mermaid
flowchart LR
    subgraph nomisma["Nomisma"]
        json["json_config"]
        base["base"]
    end
    subgraph external["External"]
        nlohmann["nlohmann/json"]
        boost["Boost"]
        catch2["Catch2"]
        python["Python"]
    end
    json --> base
    json --> nlohmann
    json -- "program_options" --> boost
    json -. "tests" .-> catch2
    json -. "configuration tooling" .-> python
```

`json_config` uses the common configuration types from `base`.

The [jcfg language guide][jcfg] defines layered configuration through worked examples. Four
components support the complete JSON configuration workflow:

- **Python generation:** `jcfggen.py` assembles inherited sections and imported fragments into
  ordinary JSON files.
- **Build integration:** the shared kit collects source configs; json_config supplies
  generation, per-section tests, cleanup and config installation helpers.
- **C++ location and loading:** applications resolve a config file, apply runtime variables and
  command-line overrides, then map and validate the configuration.
- **JSON/C++ mapping:** `NOM_JCONFIG` uses nlohmann/json with common C++ config types.
  Application structures own their validation. Macros stay in headers; reusable types and
  services use modules.

The [component guides][json-guides] document each part. The
[md_capture example][capture-example] connects the language guide to C++ application code;
[config_workflow_example][config-workflow] covers generation, loading, `--check-config`, testing
and installation. Tests exercise the full workflow and [native C++ consumers][json-consumers]
using both source integration and the installed package.

### toml_config

**Distribution license: MIT.**

Not included in the current `nom_core` bundle.

```mermaid
flowchart LR
    subgraph nomisma["Nomisma"]
        toml["toml_config"]
        base["base"]
    end
    subgraph external["External"]
        toml11["toml11"]
        boost["Boost"]
        catch2["Catch2"]
        python["Python"]
    end
    toml --> base
    toml --> toml11
    toml -- "program_options" --> boost
    toml -. "tests" .-> catch2
    toml -. "configuration tooling" .-> python
    classDef outside_core fill:#eeeeee,stroke:#999999,color:#666666
    class toml outside_core
```

The TOML workflow uses `base` for configuration types, toml11 for TOML conversion, and
Boost.Program_options for command-line parsing.

The [tcfg language guide][tcfg] maps the jcfg design to TOML. Four components support the
complete workflow:

- **Python generation:** `tcfggen.py` resolves inherited sections, literal imports, fragment
  pointers, merge/delete/override instructions and generation variables into ordinary TOML.
- **Build integration:** the shared kit collects configs; `nom_tcfg_generate()` and
  `nom_tcfg_test()` add generation, per-section checks, cleanup and installation checks.
- **C++ location and loading:** `nom::tcfg::load_config()` locates and parses the file,
  substitutes runtime variables, applies ordered overrides, maps the values and calls root
  validation. `--check-config` supports full, view and silent output modes.
- **TOML/C++ mapping:** `NOM_TCONFIG` and `NOM_TCONFIG_ENUM` supply checked numeric conversions,
  nested defaults, optional members, containers, custom converters and explicit enum names.
  Omitted optional keys preserve C++ initializers; empty optionals serialize by omission.
  TOML has no null sentinel.

The [component guides][toml-guides] follow the JSON framework's structure. Examples cover the
full configuration workflow, application arguments alongside configuration options, and the
larger `md_capture` configuration. The latter demonstrates configuration rather than operating
an exchange capture service. Validation covers generation/build tests, application CLI checks,
and [source and installed consumers][toml-consumers]. The repository's [work list][toml-todo]
records retained decisions, including the `sections` envelope and pointer addressing.

### yaml_config

**Distribution license: MIT.**

Not included in the current `nom_core` bundle.

```mermaid
flowchart LR
    subgraph nomisma["Nomisma"]
        yaml["yaml_config"]
        base["base"]
    end
    subgraph external["External"]
        fkyaml["fkYAML"]
        boost["Boost"]
        catch2["Catch2"]
        python["Python"]
    end
    yaml --> base
    yaml --> fkyaml
    yaml -- "program_options" --> boost
    yaml -. "tests" .-> catch2
    yaml -. "configuration tooling" .-> python
    classDef outside_core fill:#eeeeee,stroke:#999999,color:#666666
    class yaml outside_core
```

`yaml_config` adds the `ycfg` language, Python generation, CMake generation and deployment
helpers, a C++ loader, and native fkYAML mappings. It follows the configuration framework
structure used by JSON and TOML, with shared value types from `base`. Its C++ parser uses a
compatibility overlay on fkYAML, and its Python generator uses PyYAML. Dependency versions,
the supported YAML profile and parser fixes are documented in the component guides and parser
research below. Its first release is published; release history and validation records live
in the repository. See the [component guides][yaml-guides], [parser research][yaml-parser]
and [work plan][yaml-todo].

## 7. Logger

The two logging repositories have separate implementation and performance goals, and neither
depends on the other. `nom_core` selects `spd_logger`; `trace_logger` remains an independent,
proprietary component.

### spd_logger

**Distribution license: MIT.**

```mermaid
flowchart LR
    subgraph nomisma["Nomisma"]
        logger["spd_logger"]
        base["base"]
    end
    subgraph external["External"]
        spdlog["spdlog"]
        fmt["fmt"]
        catch2["Catch2"]
    end
    logger --> base
    logger --> spdlog
    logger --> fmt
    spdlog --> fmt
    logger -. "tests" .-> catch2
```

`spd_logger` provides the owning `nom::logger`, global `nom::main_logger`, and `LDEBUG`,
`LINFO`, `LWARN`, `LERROR` and `LALWAYS` macros. `NOM_LOG` and `NOM_LOG_NOEXCEPT` accept
an explicit logger. The global wrapper exists before `main()` and starts empty; initialize
it before use. Output and flushing run synchronously on the calling thread. Each instance
uses a single-threaded spdlog sink; concurrent use of one instance is outside its
contract. Configuration is ordinary C++ data using `base`, with console or file output and
optional rotation. Its module is `nom.spd_logger`; macros stay in a header. Start with the
[small example][logger-example].

### trace_logger

**Distribution license: Proprietary.**

Not included in the current `nom_core` bundle.

```mermaid
flowchart LR
    logger["trace_logger"]
    subgraph external["External"]
        spdlog["spdlog"]
        fmt["fmt"]
        catch2["Catch2"]
    end
    logger --> spdlog
    logger --> fmt
    spdlog --> fmt
    logger -. "test setup" .-> catch2
    classDef outside_core fill:#eeeeee,stroke:#999999,color:#666666
    class logger outside_core
```

`trace_logger` remains a prototype: the trace-capture implementation lives in
`apps/trace_logger/trace_logger.h`, while `core/trace_logger/` supplies its current library
module and logging support. It has not adopted the current `src/` layout or `import std`
toolchain. Both logger repositories pin spdlog and fmt independently, with spdlog configured to
use the external fmt library.

## 8. Performance measurement framework

**Distribution license: MIT (planned component).**

A new core component is planned for reusable performance measurement of components and
workflows. Its repository name, public API, dependencies and integration with `nom_core`
remain to be defined. The framework is not part of the current core bundle.

[memorandum]: ../memorandum.md
[layers]: layers.md
[toolchain]: toolchain-layer.md
[nom-core]: https://github.com/nomisma-labs/nom_core
[core-guide]: https://github.com/nomisma-labs/nom_core/blob/master/docs/nom_core/README.md
[base]: https://github.com/nomisma-labs/base
[assembly]: https://github.com/nomisma-labs/assembly
[json-config]: https://github.com/nomisma-labs/json_config
[spd-logger]: https://github.com/nomisma-labs/spd_logger
[toml-config]: https://github.com/nomisma-labs/toml_config
[yaml-config]: https://github.com/nomisma-labs/yaml_config
[trace-logger]: https://github.com/nomisma-labs/trace_logger
[licensing]: licensing.md
[conventions]: https://github.com/nomisma-labs/cmake_template/blob/master/docs/kit/conventions.md
[modules]: https://github.com/nomisma-labs/cmake_template/blob/master/docs/kit/build.md#modules
[build]: https://github.com/nomisma-labs/cmake_template/blob/master/docs/kit/build.md
[versioning]: https://github.com/nomisma-labs/cmake_template/blob/master/docs/kit/build.md#versioning
[config-types]: https://github.com/nomisma-labs/base/blob/master/docs/base/config_types.md
[assembly-guide]: https://github.com/nomisma-labs/assembly/blob/master/docs/assembly/understanding_applications.md
[framework]: https://github.com/nomisma-labs/assembly/blob/master/docs/assembly/framework.md
[assembly-tests]: https://github.com/nomisma-labs/assembly/blob/master/docs/assembly/tests.md
[jcfg]: https://github.com/nomisma-labs/json_config/blob/master/docs/json_config/jcfg.md
[json-guides]: https://github.com/nomisma-labs/json_config/blob/master/docs/json_config/README.md
[capture-example]: https://github.com/nomisma-labs/json_config/blob/master/apps/md_capture/README.md
[config-workflow]: https://github.com/nomisma-labs/json_config/blob/master/apps/config_workflow_example/README.md
[json-consumers]: https://github.com/nomisma-labs/json_config/blob/master/tests/integration/library_usage/README.md
[tcfg]: https://github.com/nomisma-labs/toml_config/blob/master/docs/toml_config/tcfg.md
[toml-guides]: https://github.com/nomisma-labs/toml_config/blob/master/docs/toml_config/README.md
[toml-consumers]: https://github.com/nomisma-labs/toml_config/blob/master/tests/integration/library_usage/README.md
[toml-todo]: https://github.com/nomisma-labs/toml_config/blob/master/TODO.md
[yaml-guides]: https://github.com/nomisma-labs/yaml_config/blob/master/docs/yaml_config/README.md
[yaml-parser]: https://github.com/nomisma-labs/yaml_config/blob/master/docs/yaml_config/parser_research.md
[yaml-todo]: https://github.com/nomisma-labs/yaml_config/blob/master/TODO.md
[logger-example]: https://github.com/nomisma-labs/spd_logger/blob/master/apps/logger_example/main.cpp
