# Specs and the backlog

Applies when writing a spec (`spec-task`, `interview-to-spec`), parking a task (`park`), or drawing a visual of a task (`visualize`, `mermaid-visualize`). The task queue is `docs/backlog/`; its index is `docs/backlog/README.md`, one row per item. Spec folders and single-file items such as `follow-ups.md` share that one queue.

## Where things live

- **MUST** — a spec is a folder `docs/backlog/<slug>/` whose index is `README.md`, like the specs already in the queue, and it gets a row in the queue index. An item nothing links to is an item nobody picks up — and the Markdown gate fails on it.
- **MUST** — a parked task is a card `docs/backlog/<slug>.md` with its own row in the same index. When the task already has a spec folder, the index keeps one row: the folder's, with its status set to parked and a link to the card.
- **MUST** — a visual lives inside the spec folder it belongs to. A visual anywhere else under `docs/` is an unreachable document, which the Markdown gate rejects.
- A spec is a queue item, not an implementation contract: the code stays the source of truth, and a spec that disagrees with it is a discrepancy to raise.

## What a spec covers

- **PREFER** — name whose problem it is: the maintainer who gates work items in the tracker, the operator running the connector next to `worc`, or a maintainer of this repository.
- **PREFER** — flag every surface the task touches that someone else depends on: the tracker labels and comments the connector writes, the task files it drops into `tasks/preparing/`, its configuration keys, and the operator-facing files shipped under `src/worc_connect/packaged/`.
- **PREFER** — when a task spans this repository and the orchestrator, say which phases land where; the worc-side phases live in the orchestrator repository's copy of the spec.
