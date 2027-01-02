# Component layer: Communication, execution and API facilities

Updated 2 January 2027.

The [memorandum][architecture] places reusable runtime components above the
[core layer][core]. Applications compose these components into workflows described in the
[application layer][applications]. Component APIs, usage constraints and validation evidence
live with their code.

The [license register][licensing] records each repository's distribution terms.
SUL 1.0 stands for Sustainable Use License 1.0.

## Components and status

| Component | Distribution license | Responsibility | Status |
| --- | --- | --- | --- |
| [asio_comm][asio-comm] | SUL 1.0 | TLS WebSocket, HTTPS/HTTP/1.1 and timers based on Boost.Asio and Boost.Beast | Implemented; consumes core dependencies through `nom_core`. Further validation and feature work remain. |
| [app][app] | MIT | Application configuration and lifecycle control | Used by the capture and replay applications. |
| [md][md] | SUL 1.0 | Raw market-data events and recording | Writes indexed capture sessions. |
| [market][market] | SUL 1.0 | Instruments, symbol and ID lookup, prices and quantities | Supplies the market model used by feed handlers and order execution. |
| [sim_core][sim-core] | SUL 1.0 | Simulation clock, scheduler, timers and lifecycle events | Released. Supports simulations with or without market data. |
| [feed_handler][feed-handler] | SUL 1.0 | Live feeds, replay and order books | Uses `market` and `md` for market data and `sim_core` for timed replay. |
| [order_exec][order-exec] | Proprietary | Order submission, cancellation and tracking | Under development in a private repository. |
| Shared runtime integration (`nom_services`) | SUL 1.0 (planned) | Execution-context and lifecycle facilities reused across applications | Planned. Today `asio_comm` provides `asio_service` and `app` provides `app_control`. |
| Multithreading facilities | Unassigned; repository undefined | Execution domains, worker lifecycle and explicit event transfer between threads | Future work; interfaces and repository boundaries remain to be designed. |
| Application API facilities | Unassigned; repository undefined | Expose application commands, queries and event streams to external clients | Future work; protocol, interface style and framework remain undecided. |

Additional components can join this layer as applications need them. Trading strategies and
capture/storage policy belong to applications. Exchange-specific subscription semantics
belong to feed adapters, including examples hosted in `asio_comm`, rather than its
reusable transport API.

## Repository dependencies

Arrows point to direct repository dependencies among applications and libraries.
On the `wip` branch, `order_exec` brings in `sim_core` only when building apps or
tests, as shown by the dashed arrow.

```mermaid
flowchart LR
    capture["md_capture"] --> md["md"]
    demo["simulator"] --> feed["feed_handler"]
    feed --> md
    feed --> market["market"]
    feed --> sim["sim_core"]
    orders["order_exec"] --> market
    orders --> app["app"]
    orders -. "apps and tests" .-> sim
    md --> app
    app --> comm["asio_comm"]
    comm --> core["nom_core"]
    market --> core
    sim --> core
```

The [simulator demo][demo] gets `sim_core` through `feed_handler`. Both `feed_handler`
and `order_exec` use `market` directly for instrument lookup, prices and quantities.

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

The communication library links `nom::core`. Its installed package resolves `nom_core`,
which supplies the four core libraries shown below.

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

The [examples][examples] show how market-data feeders and symbol providers use WebSocket
and HTTPS with Assembly/relay. Exchange adapters handle application heartbeats, subscriptions,
payload interpretation and data freshness. Applications own reconnection and persistence policy.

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

`nom.market` defines exchanges, symbols, instruments and sides. The
[instrument store][instrument-store] assigns IDs in configuration order and lets components
look up an instrument by symbol or ID. The [decimal types][decimals] `nom::price` and
`nom::qty` represent prices and quantities. The module provides helpers for parsing decimal
values and formatting them to the precision of an instrument's tick and lot sizes.

## Simulation time (`sim_core`)

[`nom.sim_core`][sim-guide] provides the event scheduler, timers and the
`nom::sim::time_service` assembly node. Nodes read the clock through `ctx.current_time()`
and create timers through `ctx.create_timer()`. Each timer manages one scheduled event.

`nom::event::sim::started` sets the start time. Advancing the clock to a timestamp runs
timers due strictly before it. `nom::event::sim::finished` runs timers through the later
of the supplied end time and the current clock time, including timers due exactly then.
The application can supply timestamps directly, so a simulation can run without a feed.

## Feed handling (`feed_handler`)

`nom.feed_handler` uses the instruments from `nom.market` and turns raw messages from
`nom.md` into depth, ticker and trade events. Order books use their own `nom::ob::price`,
`nom::ob::qty` and `nom::ob::fmt_decimal` aliases.

The [OKX replay example][okx-replay] uses `nom::sim::file_feeder` to merge recordings by
receive time. It compares the native and reconstructed books after each book update.

In [`sim_feeder`][sim-feeder], `nom::sim::feed_handler` merges streams across exchanges
and emits the simulation lifecycle events. Each feed's `nom::sim::time_originator` passes
the row's exchange timestamp to the clock before the native book changes. A late row
is processed at the current simulation time.
`nom::sim::feed_delay_channel` schedules delivery for the recorded receive time. By then,
the native book may already contain later updates.

## Order execution (`order_exec`)

The `nom.order_exec` module is under development. Its gateway submits and cancels orders.
The tracker updates each order's state as reports arrive. Both use the instrument and
decimal types from `nom.market`. The planned simulation tests use `sim_core` to control
the timing of order events without replaying market data.

## Future execution and multithreading components

Define execution-domain ownership, startup/shutdown and cross-thread event delivery before
adding worker facilities. Queued transfer needs owned data, ordering, backpressure and a clear
point at which callbacks have stopped. The existing synchronous relay does not supply those
guarantees by itself.

The communication repository contains an execution/simulation proposal covering engines,
executors, clock domains and replay. `asio_comm` provides live timers and `sim_core` provides
simulated timers. Backend-neutral execution remains future work.

## Future application API components

The [simulator demo][demo] uses WebSocket and Cap’n Proto for its strategy API. The choice
of protocol, serialization format and framework for a reusable component remains open.
Options include HTTP/REST and a binary RPC interface where efficiency requirements justify it.
Prior experience makes gRPC a less attractive option.

Define the required clients, commands, queries and event subscriptions before selecting the
approach. Assess compatibility/versioning, authentication, deadlines, cancellation and
backpressure alongside measured performance and integration complexity. Applications own the
domain operations and access policy; this component supplies the reusable API infrastructure.

[architecture]: ../memorandum.md#architecture-directory
[core]: core-layer.md
[applications]: application-layer.md
[licensing]: licensing.md#repository-license-register
[asio-comm]: https://github.com/nomisma-labs/asio_comm
[app]: https://github.com/nomisma-labs/app
[md]: https://github.com/nomisma-labs/md
[market]: https://github.com/nomisma-labs/market
[sim-core]: https://github.com/nomisma-labs/sim_core
[feed-handler]: https://github.com/nomisma-labs/feed_handler
[order-exec]: #order-execution-order_exec
[demo]: application-layer.md#simulator-demo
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
[decimals]: https://github.com/nomisma-labs/market/blob/master/docs/market/README.md#prices-and-quantities
[sim-guide]: https://github.com/nomisma-labs/sim_core/blob/master/docs/sim_core/README.md
[okx-replay]: https://github.com/nomisma-labs/feed_handler/blob/master/apps/okx/okx_feed_replay/README.md
[sim-feeder]: https://github.com/nomisma-labs/feed_handler/blob/master/apps/sim_feeder/README.md
