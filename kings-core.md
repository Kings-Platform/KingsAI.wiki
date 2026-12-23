# kings-core

Agents and skills that work in **any project**. They carry no project paths: they read the project's `AGENTS.md` or `CLAUDE.md` for what they need and fall back to the defaults in [Project conventions](#project-conventions).

Source: [`plugins/kings-core`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-core).

#### Index

- [Components](#components)
- [Flow](#flow)
- [Project conventions](#project-conventions)

## Components

| Component | Type | What it does |
|---|---|---|
| `docs-sync` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Keeps the project's living docs in sync with what a session delivered; works from a written summary, never from the conversation. Then prunes the project's memory entries the docs now cover |
| `style-review` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Reviews a branch's diff against the written standard — reports, never edits |
| `readme-writer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Writes or reviews the README of one repository for `readme-style`; reports what left it and where that content lives |
| `pre-review` | ![Skill](https://img.shields.io/badge/skill-blue) | The cycle around `style-review` before human review |
| `code-review-analysis` | ![Skill](https://img.shields.io/badge/skill-blue) | A round of PR review comments, recorded in `CR-<PR>.md` |
| `new-demand` | ![Skill](https://img.shields.io/badge/skill-blue) | Opens a demand: inputs, context, doc with timeline, plan |
| `readme-style` | ![Skill](https://img.shields.io/badge/skill-blue) | README standard: a summary of the project, how to start, and an optional demonstration. Details go to the wiki or site |
| `fig-layout` | ![Skill](https://img.shields.io/badge/skill-blue) | Reads a Figma `.fig` with `kings fig-parse` (KingsScript) |

## Flow

> [!NOTE]
> Closing a unit of work.

```mermaid
flowchart LR
    A[Work done on a branch] --> B[pre-review skill]
    B --> C[style-review agent]
    C -->|report| B
    B --> D[Human review on the PR]
    D --> E[code-review-analysis skill]
    E --> F[CR-PR.md]
    A --> G[docs-sync agent]
    G --> H[Living docs updated]
    H --> I[Project memory pruned of what the docs cover]
```

## Project conventions

Skills and agents carry no project paths. They read the project's `AGENTS.md` or `CLAUDE.md` for what they need, and fall back to a default when it's silent:

| The skills need to know | Default when the project's file doesn't say |
|---|---|
| Docs folder | `.ai/`, or `docs/` when that's already the convention |
| Index of work (demands and their status) | `demandas/README.md` in the docs folder |
| Where a demand's docs live | `demandas/<name>/` |
| Style guide and conventions | `style-guide/` and `conventions/` in the docs folder |
| Branching model and a branch's base | Never assumed — asked |
| Who commits and opens PRs | The user; the AI drafts |
| Building or running the app | Not allowed — static checks only |
| Extra steps (ticket fields, notifications) | None |
| A shared guide outside the repo | A named path (`SWIFT_STYLE_GUIDE`) — never a machine path |

A company or project plugin adds its own specifics on top — never by editing `kings-core`.
