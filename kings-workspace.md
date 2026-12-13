# kings-workspace

The process roles of a technical team — the "Kings Team". A plan the user approved becomes stages, cards
and a flow on the board, and the board stays in step with the work. Tool-agnostic: which board (and how
it's written) comes from the `KINGS_BOARD` named path, so the same plugin serves a personal Notion or a
company's board.

Source: [`plugins/kings-workspace`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-workspace).

#### Index

- [Components](#components)
- [Base flow](#base-flow)
- [Requirements](#requirements)

## Components

| Component | Type | What it does |
|---|---|---|
| `tpo` | ![Skill](https://img.shields.io/badge/skill-blue) | Technical Product Owner. Takes an approved plan, reads the project's process doc and the open items, and shows the breakdown: stages used, order and parallels, each card draft and the Mermaid flow. Creates nothing before the user's ok, then hands the creation to `board` |
| `tpo-planner` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. Read-only; turns plan + process into the fixed breakdown shape, listing open questions instead of guessing |
| `board` | ![Skill](https://img.shields.io/badge/skill-blue) | Board operations: epic and items, parent/child, stage, status, PR, blocked, closing the epic, and redrawing the epic's flow with `flow.py` |
| `board-writer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Executes resolved operations exactly as the board profile says and reads them back |

## Base flow

Stages (each optional, a stage may have zero or many cards; Status stays generic, the stage is its own
field): Investigation → POC → Decision (go/stop) → Infra/CI → Prototype → Design System (if needed) ∥ Test
scenarios → Implementation ∥ Tests → Delivery. The canonical table is `skills/tpo/references/stages.md`.

The epic's flow is a Mermaid flowchart: green done, blue in progress, grey to do, dashed skipped; the
decision is a rhombus with go/stop exits.

## Requirements

- `KINGS_BOARD` named path pointing to a board profile (tool, ids, fields, statuses, status map, where the
  flow lives). A project overrides it in its `CLAUDE.md` or `CLAUDE.local.md`
- The tool the profile names (for a Notion board: the `ntn` CLI and `kings-general:notion-manage`)
