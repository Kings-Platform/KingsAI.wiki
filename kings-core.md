# kings-core

Agents and skills that work in **any project**. They carry no project paths: they read the project's `CLAUDE.md` for what they need and fall back to the defaults listed in the README's [Project conventions](https://github.com/Kings-Platform/KingsAI#project-conventions).

Source: [`plugins/kings-core`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-core).

#### Index

- [Components](#components)
- [Flow](#flow)

## Components

| Component | Type | What it does |
|---|---|---|
| `docs-sync` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Keeps the project's living docs in sync with what a session delivered; works from a written summary, never from the conversation |
| `style-review` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Reviews a branch's diff against the written standard — reports, never edits |
| `pre-review` | ![Skill](https://img.shields.io/badge/skill-blue) | The cycle around `style-review` before human review |
| `code-review-analysis` | ![Skill](https://img.shields.io/badge/skill-blue) | A round of PR review comments, recorded in `CR-<PR>.md` |
| `new-demand` | ![Skill](https://img.shields.io/badge/skill-blue) | Opens a demand: inputs, context, doc with timeline, plan |
| `readme-style` | ![Skill](https://img.shields.io/badge/skill-blue) | README standard |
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
```
