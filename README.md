# EventConductor demo workflows

Example workflow definitions (`.ec` files) imported by the EventConductor orchestrator
at startup via `workflow.git-import`. Each `.ec` file is a workflow definition in YAML or
JSON (EventConductor's first-class extension); edit them as a graph or as text with the
[VS Code / IntelliJ plugins](https://eventconductor.io/guides/ide-plugins/).

- `workflows/order-processing.ec` — a saga with compensation (charge → refund on failure).
- `workflows/notify-parallel.ec` — FORK to parallel channels, joined by a `JOIN·AND` barrier.

Push a change here and the orchestrator reloads it (git webhook), so the plugin → git → engine
→ web loop is end-to-end.
