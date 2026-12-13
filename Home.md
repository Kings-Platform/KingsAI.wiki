# Kings AI Base

A [Claude Code](https://code.claude.com) marketplace with reusable **agents** and **skills**, one plugin per context. The repo's [README](https://github.com/Kings-Platform/KingsAI#readme) covers install and conventions; this wiki documents **what each plugin does and how its pieces fit**.

## Plugins

| Plugin | Scope | Page |
|---|---|---|
| `kings-core` | Any project: living docs, style review, code review rounds, new demands, README style, Figma files | [kings-core](kings-core) |
| `kings-general` | General-purpose utilities, outside any project or workflow: site icons, remote Claude Code sessions, handling Notion pages and databases | [kings-general](kings-general) |
| `kings-swift` | Swift and iOS: code style and unit tests, driven by the `SWIFT_STYLE_GUIDE` and `SWIFT_UNIT_TESTS` named paths | [kings-swift](kings-swift) |
| `kings-workspace` | Process roles: a TPO that turns an approved plan into stages, cards and a flow, and the board keeper, through the `KINGS_BOARD` named path | [kings-workspace](kings-workspace) |

## Two ideas behind every plugin

**Skills hold the order, not the rules.** A skill says what to read, who does what and what not to decide alone. The rules live in a guide or a profile the skill reads through a **named path** (`SWIFT_STYLE_GUIDE`, `SWIFT_UNIT_TESTS`…). When a rule changes, the skill doesn't — and the same plugin serves another person or another company by pointing the name elsewhere.

**Agents are closed scripts with minimal tools.** The heavy or risky work (running tests, driving a browser, writing a log) goes to a subagent with only the tools it needs and a fixed output shape. The main session reads a short result, not the raw pages.

## Install, in short

```bash
claude plugin marketplace add Kings-Platform/KingsAI
claude plugin install kings-core@kingsai --scope user
```

Named paths: defaults ship in `claude-md/paths.md`; a machine overrides a name in `~/.kings-ai/paths.md`. Details in the README's [Named paths](https://github.com/Kings-Platform/KingsAI#named-paths).

## Editing this wiki

Wiki changes ship with the pull request that needs them: push them to the branch `pr-<PR number>` of
`KingsAI.wiki.git`, never straight to `master`. When the PR merges, the `wiki-sync` workflow merges that
branch into `master` and deletes it.
