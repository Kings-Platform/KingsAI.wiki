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
| `board` | ![Skill](https://img.shields.io/badge/skill-blue) | Board operations through `board.py`, one command each: `item`/`epic` (with `--check` and duplicate refusal; the new page takes the icon of its project's page), `set`, `find`, `flow` (redraws the epic's Mermaid flow in place) and `close-check`. The card body follows `templates/item.md`; it is markdown with pictures, toggles, checklists and code, and `references/card-body.md` has the sections of each kind. Also reviews the cards of a whole project: `audit` lists what is missing or wrong without changing anything, and `body` adds text to a page without touching what is there |
| `board-writer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Runs one `board.py` command with values already decided and returns its output verbatim |
| `pr-evidence` | ![Skill](https://img.shields.io/badge/skill-blue) | Evidence of a PR: what to capture for each kind of change, the page on the board (`board.py evidence`) linked to its card, and the approval left to the user |
| `git-delivery` | ![Skill](https://img.shields.io/badge/skill-blue) | From finished work to a merged PR, in any repository: branch, commit, PR opened directly for review, merge after the approval, sync and cleaning merged branches. The rules come from the repository |
| `git-operator` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Creates a branch, commits and pushes, or cleans merged branches, with values already decided |
| `pr-operator` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Opens, edits, audits or merges one PR, with values already decided |
| `user-flow` | ![Skill](https://img.shields.io/badge/skill-blue) | Draws the flow of a feature in draw.io from one JSON file, with or without the app's screens: happy path, every failure with its code, and what is possible after each. `check` finds crowded or unlabeled arrows |
| `flow-scenarios` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. Turns an approved flow and an approved scenario list into one drawing per scenario, without touching the flow, and reports scenarios the flow can't show and paths no scenario walks |

## Base flow

Stages (each optional, a stage may have zero or many cards; Status stays generic, the stage is its own
field): Investigation → POC → Decision (go/stop) → Infra/CI → Prototype → Design System (if needed) ∥ Test
scenarios → Implementation ∥ Tests → Delivery. The canonical table is `skills/tpo/references/stages.md`.

The epic's flow is a Mermaid flowchart: green done, blue in progress, grey to do, dashed skipped; the
decision is a rhombus with go/stop exits.

## Requirements

- `KINGS_BOARD` named path pointing to a board profile: a README for people and a `board.json` the script
  reads (tool, ids, fields, statuses, status map, where the flow lives). With more than one done status, the README says which one a
  card takes. A project overrides it in its `AGENTS.md` or `CLAUDE.md` (or in `CLAUDE.local.md`, only where
  the project uses `CLAUDE.md`: that file makes Claude Code ignore `AGENTS.md`)
- The tool the profile names (for a Notion board: the `ntn` CLI and `kings-general:notion-manage`)
- `user-flow`: Python 3.10+ and the [draw.io desktop app](https://github.com/jgraph/drawio-desktop/releases) to export the images
