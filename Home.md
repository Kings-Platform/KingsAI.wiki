# Kings AI Base

A [Claude Code](https://code.claude.com) marketplace with reusable **agents** and **skills**, one plugin per context. The repo's [README](https://github.com/Kings-Platform/KingsAI#readme) is the summary; this wiki documents **what each plugin does and how its pieces fit**, and [how the repository is maintained](Maintenance).

## Plugins

| Plugin | Scope | Page |
|---|---|---|
| `kings-core` | Any project: living docs, style review, code review rounds, new demands, README style, Figma files | [kings-core](kings-core) |
| `kings-general` | General-purpose utilities, outside any project or workflow: site icons, handing design work to OpenDesign, remote Claude Code sessions, handling Notion pages, databases and automations, reading and editing Strava activities, clearing chosen items from Chrome history, freeing disk space on a Mac | [kings-general](kings-general) |
| `kings-swift` | Swift and iOS: code style and unit tests, driven by the `SWIFT_STYLE_GUIDE` and `SWIFT_UNIT_TESTS` named paths | [kings-swift](kings-swift) |
| `kings-workspace` | The Kings Team, process roles that run a delivery: a TPO that breaks an approved plan into staged cards, a board keeper that creates and updates them with a flow diagram per epic, and user flows drawn in draw.io, with one drawing per test scenario. Also the steps from finished work to a merged pull request. Driven by the `KINGS_BOARD` named path | [kings-workspace](kings-workspace) |
| [`kings-career`](https://github.com/Kings-Products/KingsCareer) (own repository, listed here) | Job search as an operation: find roles, screen a posting, apply through an ATS or by email, reach out on LinkedIn, triage the inbox, prepare for interviews — with the human approving what goes out. Driven by the `CAREER_PROFILE` named path | [KingsCareer wiki](https://github.com/Kings-Products/KingsCareer/wiki) |

Company-specific plugins live in their own private marketplaces, installed next to this one.

## Two ideas behind every plugin

**Skills hold the order, not the rules.** A skill says what to read, who does what and what not to decide alone. The rules live in a guide or a profile the skill reads through a **named path** (`SWIFT_STYLE_GUIDE`, `SWIFT_UNIT_TESTS`…). When a rule changes, the skill doesn't — and the same plugin serves another person or another company by pointing the name elsewhere.

**Agents are closed scripts with minimal tools.** The heavy or risky work (running tests, driving a browser, writing a log) goes to a subagent with only the tools it needs and a fixed output shape. The main session reads a short result, not the raw pages.

## Install, in short

```bash
claude plugin marketplace add Kings-Platform/KingsAI
claude plugin install kings-core@kingsai --scope user
```

Named paths: defaults ship in `claude-md/paths.md`; a machine overrides a name in `~/.kings-ai/paths.md`. Details in [Named paths](Global-instructions#named-paths). Scopes and updates: [Install and updates](Install-and-updates).

## Editing this wiki

Wiki changes ship with the pull request that needs them: push them to the branch `pr-<PR number>` of
`KingsAI.wiki.git`, never straight to `master`. When the PR merges, the `wiki-sync` workflow merges that
branch into `master` and deletes it.
