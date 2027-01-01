# Component layer: Communication, execution and API facilities

Updated 2 January 2027.

The [memorandum][architecture] places reusable runtime components above the
[core layer][core]. Applications compose these components into workflows described in the
[application layer][applications]. Component APIs, usage constraints and validation evidence
live with their code.

The selected distribution license for `asio_comm` and the planned `nom_services` repository is
**Sustainable Use License 1.0 (SUL 1.0)**, under the [licensing plan][licensing]. `asio_comm`
records these source-available terms in its repository notices; `nom_services` remains planned.
Future component repositories need an explicit selection.

## Components and status

| Component | Distribution license | Responsibility | Status |
| --- | --- | --- | --- |
| [asio_comm][asio-comm] | SUL 1.0 | TLS WebSocket, HTTPS/HTTP/1.1 and timers based on Boost.Asio and Boost.Beast | Implemented; consumes core dependencies through `nom_core`. Further validation and feature work remain. |
| [app][app] | MIT | Application configuration and lifecycle control | Used by the capture applications. |
| [md][md] | SUL 1.0 | Raw market-data events and recording | Writes indexed capture sessions. |
| [market][market] | SUL 1.0 | Instruments, symbol and ID lookup, prices and quantities | Supplies the market model used by feed handlers and order execution. |
| [feed_handler][feed-handler] | SUL 1.0 | Feed parsing and order books | Uses `market` and `md` for live feeds and replay. |
| [simulator][simulator] | SUL 1.0 | Simulation time, event scheduling and timers | Implemented and used in the OKX replay example. |
| Shared runtime integration (`nom_services`) | SUL 1.0 (planned) | Execution-context and lifecycle facilities reused across applications | Planned. Today `asio_comm` provides `asio_service` and `app` provides `app_control`. |
| Multithreading facilities | Unassigned; repository undefined | Execution domains, worker lifecycle and explicit event transfer between threads | Future work; interfaces and repository boundaries remain to be designed. |
| Application API facilities | Unassigned; repository undefined | Expose application commands, queries and event streams to external clients | Future work; protocol, interface style and framework remain undecided. |

Additional components can join this layer as applications need them. Trading strategies and
capture/storage policy belong to applications. Exchange-specific subscription semantics
belong to feed adapters, including examples hosted in `asio_comm`, rather than its
reusable transport API.

## Communication: asio_comm

**Distribution license: Sustainable Use License 1.0 (source available).**

The `nom.asio_comm` module includes the following components.

- [nom::asio_service][asio-service] supplies the assembly context with an Asio I/O context
  and a timer factory.
- [nom::web_socket][web-socket]: TLS WebSocket lifecycle and events, validated parameters,
  message limits, connection deadlines, automatic server-Ping replies and optional
  active/passive control-Ping monitoring.
- [nom::https][https]: asynchronous HTTP/1.1 over verified TLS, bounded request queuing and
  connection/request/shutdown deadlines. One request/response exchange is active at a time.
- [nom::timer][timer]: one-shot monotonic scheduling with generation-safe cancellation/rearming
  and move support.

Protocol state machines make completion, failure, cancellation and ownership transitions
explicit. Public client `close()` is silent and immediate. WebSocket sends currently block the
calling thread; HTTPS sends use the asynchronous queue. Calls and callbacks must be serialized
within the component's execution domain. The library does not create an application worker pool.

The source repository composition is shown below. `nom_core` supplies the core component
targets; `asio_comm` still links the targets it uses explicitly, and installed packages find
those component packages directly. `json_config` comes with the facade but is not used by the
communication library.

```mermaid
flowchart LR
    comm["asio_comm"] --> core["nom_core"]
    core --> base["base"]
    core --> assembly["assembly"]
    core --> logger["spd_logger"]
    core --> json["json_config"]
    comm --> boost["Boost.Asio / Beast / URL"]
    comm --> tls["OpenSSL"]
    comm --> threads["System thread support"]
```

The [toolchain layer][toolchain], currently implemented by `cmake_template`, supplies the shared
CMake kit and validation tools. Assembly/relay composes example applications and routes events
synchronously. Its routing does not schedule work or transfer ownership across threads.

The [examples][examples] include 20 market-data feeders and 19 WebSocket/HTTPS symbol providers,
with API references and explicit Assembly/relay integration. These are integration examples,
not complete capture services. Exchange adapters own application heartbeats, subscriptions,
payload interpretation and useful-data freshness; an application owns reconnection and
persistence policy.

Local build and source/installed-consumer checks cover dependency integration. Detailed test
results and [saved live checks][connectivity] belong with the repository. Short connectivity
checks do not establish sustained availability, lossless capture, private-feed or
order-execution readiness.

Remaining communication work is tracked in the repository's [work plan][work-plan] and
[WebSocket stages][websocket-stages]: long-running Ping/network-loss validation, close-timeout
coverage, the exception audit, HTTP sending enhancements and optional transport choices. The
[backlog][backlog] also tracks future CI/CD connectivity checks and a possible GitHub
results dashboard.

The source links above use the implemented [src/ layout][layout].

## Application lifecycle (`app`)

`nom.app` defines the lifecycle events shared by application nodes. `config_owner` validates
the application configuration before the nodes are constructed and makes it available
through `ctx.cfg()`. [app_control][app-control] coordinates startup, periodic health checks,
timed exit and shutdown.

## Market-data recording (`md`)

`nom.md` defines `nom::event::market_data`, the raw message and receive timestamp
(`recv_ts`) shared by live capture and replay. During capture, `md_sink` passes each message to
[md_logger][md-logger], which copies the payload for a writer thread. `md_session_store` writes
hourly files and maintains the session index used for replay.

## Market model (`market`)

`nom.market` defines exchanges, symbols, instruments, prices and quantities.
The [instrument store][instrument-store] assigns IDs in configuration order and lets
components look up an instrument by symbol or ID. Applications can use these definitions
and decimal helpers by linking `nom::market` directly.

## Feed handling (`feed_handler`)

`nom.feed_handler` uses the instruments from `nom.market` and turns raw messages from
`nom.md` into depth, ticker and trade events. Order books use their own `nom::ob::price`,
`nom::ob::qty` and `nom::ob::fmt_decimal` aliases.

In the [OKX replay example][okx-replay], `nom::sim::file_feeder` merges per-instrument
recordings by receive time. The OKX parser decodes each row. The order book builder maintains
a native book for each instrument and can emit the level updates needed to reconstruct a second
book for validation.

## Simulation time (`simulator`)

`nom.simulator` provides the `nom::sim::time_service` assembly node. Other nodes read simulation
time through `ctx.current_time()` and create timers through `ctx.create_timer()`. Each timer
created this way manages one event in the service's `event_scheduler`. The timer retains its
callback across cancellation and expiry until the node replaces it. The scheduler runs callbacks
as simulation time advances.

In [sim_okx_feeder][sim-okx-feeder], `orig_time_catcher` passes each row's exchange timestamp
to the time service before forwarding the row to the order book builder. Timers due earlier run
first. Rows at a timer's deadline take precedence over that timer. A late row is processed at
the current simulation time without moving the clock backwards.

## Future execution and multithreading components

Define execution-domain ownership, startup/shutdown and cross-thread event delivery before
adding worker facilities. Queued transfer needs owned data, ordering, backpressure and a clear
point at which callbacks have stopped. The existing synchronous relay does not supply those
guarantees by itself.

The communication repository contains an execution/simulation proposal covering engines,
executors, clock domains and replay. `asio_comm` and `simulator` now provide live and
simulated timers respectively. Backend-neutral execution remains future work. Keep those
contracts reusable across communication clients and applications rather than embedding them
in an exchange feeder.

## Future application API components

Provide reusable facilities for exposing application functionality to external clients.
The API approach remains open: a conventional HTTP/REST interface or an RPC/binary alternative
where efficiency requirements justify it. gRPC is not preferred given prior experience with it;
no protocol, serialization format or framework has been selected.

Define the required clients, commands, queries and event subscriptions before selecting the
approach. Assess compatibility/versioning, authentication, deadlines, cancellation and
backpressure alongside measured performance and integration complexity. Applications own the
domain operations and access policy; this component supplies the reusable API infrastructure.

[architecture]: ../memorandum.md#architecture-directory
[core]: core-layer.md
[applications]: application-layer.md
[licensing]: licensing.md
[asio-comm]: https://github.com/nomisma-labs/asio_comm
[app]: https://github.com/nomisma-labs/app
[md]: https://github.com/nomisma-labs/md
[market]: https://github.com/nomisma-labs/market
[feed-handler]: https://github.com/nomisma-labs/feed_handler
[simulator]: https://github.com/nomisma-labs/simulator
[asio-service]: https://github.com/nomisma-labs/asio_comm/blob/master/src/asio_comm/asio_service.cppm
[web-socket]: https://github.com/nomisma-labs/asio_comm/blob/master/docs/asio_comm/web_socket.md
[https]: https://github.com/nomisma-labs/asio_comm/blob/master/docs/asio_comm/https.md
[timer]: https://github.com/nomisma-labs/asio_comm/blob/master/docs/asio_comm/timer.md
[toolchain]: toolchain-layer.md
[examples]: https://github.com/nomisma-labs/asio_comm/blob/master/apps/README.md
[connectivity]: https://github.com/nomisma-labs/asio_comm/blob/master/apps/conn_test_summary.md
[work-plan]: https://github.com/nomisma-labs/asio_comm/blob/master/src/asio_comm/current_work.md
[websocket-stages]: https://github.com/nomisma-labs/asio_comm/blob/master/src/asio_comm/ws_current_work.md
[backlog]: https://github.com/nomisma-labs/asio_comm/blob/master/TODO.md
[layout]: layers.md#repository-layout
[app-control]: https://github.com/nomisma-labs/app/blob/master/docs/app/app_control.md
[md-logger]: https://github.com/nomisma-labs/md/blob/master/docs/md/md_logger.md
[instrument-store]: https://github.com/nomisma-labs/market/blob/master/docs/market/instrument_store.md
[okx-replay]: https://github.com/nomisma-labs/feed_handler/blob/master/apps/okx/okx_feed_replay/README.md
[sim-okx-feeder]: https://github.com/nomisma-labs/simulator/blob/master/apps/okx/sim_okx_feeder/main.cpp
