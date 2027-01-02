# Application layer: Market-data capture and trading workflows

Updated 2 January 2027.

The [memorandum][architecture] places applications above the [component layer][components].
Applications depend on components and obtain [core components][core] transitively through
those dependencies. An application composes components into an operational workflow and owns
configuration, deployment, lifecycle policy and the interpretation of results.

## Applications and current status

| Application | Distribution license | Role | Current work |
| --- | --- | --- | --- |
| [md_capture][md-capture] | **SUL 1.0** | Capture exchange market data for analysis and replay. | Under development. |
| [simulator][simulator] | **SUL 1.0** | Replay captured market data and demonstrate paper trading. | Proof of concept. |
| Simulation platform | **Proprietary** | Compose runtime components and simulation models to run trading workflows in a controlled environment. | Planned. |
| Live trading platform | **Proprietary** | Compose live market data, strategy decisions and order execution with application lifecycle and operational policy. | TBD |
| Backtester | **Proprietary** | Evaluate strategies against historical data and produce results for comparison and analysis. | TBD |

Distribution licenses follow the [licensing plan][licensing].

## Market-data capture

The [capture applications][md-capture] in `apps/md_capture/` collect market data and symbol
information from exchanges for historical analysis and replay. They use the [md component][md]
to record messages and index capture sessions.

## Simulator demo

The [simulator][simulator] in `apps/simulator/` is a proof of concept distributed under
SUL 1.0. The planned simulation platform is a separate proprietary project.

The demo combines replay from [feed_handler][feed-handler] with its own order manager,
order gateway, exchange simulator and account manager. The `nom.order_manager` module
defines the demo's order requests and execution reports. The private
[`order_exec` component][order-exec] is independent of the demo.

- [`example_strategy`][paper] places and cancels simulated limit orders on several
  exchanges and processes the resulting execution reports.
- The [strategy API demo][strategy-api] replays an OKX perpetual swap. The browser
  shows the book, orders, balances and P&L. Stopping the strategy requests cancellation
  of any outstanding order while replay continues.
- [`sim_okx_feeder`][sim-okx-feeder] demonstrates timed replay for OKX. The
  multi-exchange [`sim_feeder` example][sim-feeder] lives in `feed_handler`.

### Simulation time

The demo imports `nom.sim_core` directly. Its CMake target `nom::sim_core` comes from
`feed_handler` as a public dependency. The [`time_service` node][sim-core] gives market
data, orders and execution reports a shared clock. The exchange simulator sees changes
to the native book at exchange time.
The strategy sees the reconstructed book at the recorded receive time. The order gateway
models the delays on the request and response paths separately.

[architecture]: ../memorandum.md#architecture-directory
[components]: component-layer.md
[core]: core-layer.md
[md-capture]: https://github.com/nomisma-labs/md_capture
[licensing]: licensing.md
[md]: component-layer.md#market-data-recording-md
[feed-handler]: component-layer.md#feed-handling-feed_handler
[sim-core]: component-layer.md#simulation-time-sim_core
[order-exec]: component-layer.md#order-execution-order_exec
[simulator]: https://github.com/nomisma-labs/simulator
[paper]: https://github.com/nomisma-labs/simulator/blob/master/docs/simulator/paper_trading.md
[strategy-api]: https://github.com/nomisma-labs/simulator/blob/master/apps/strategy_api/README.md#start-the-demo
[sim-okx-feeder]: https://github.com/nomisma-labs/simulator/blob/master/docs/simulator/md_delay_channel.md
[sim-feeder]: https://github.com/nomisma-labs/feed_handler/blob/master/apps/sim_feeder/README.md
