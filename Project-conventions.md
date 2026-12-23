# Project conventions

Skills and agents carry no project paths. They read the project's `AGENTS.md` or `CLAUDE.md`, and use a default
when it says nothing.

| What they need to know | Default |
|---|---|
| Docs folder | `.ai/`, or `docs/` when that is already the convention |
| Index of work (demands and their status) | `demandas/README.md` in the docs folder |
| Where a demand's docs live | `demandas/<name>/` |
| Style guide and conventions | `style-guide/` and `conventions/` in the docs folder |
| Branching model and the base of a branch | None: it asks |
| Who commits and opens pull requests | You; the AI drafts |
| Building or running the app | Not allowed, only static checks |
| Extra steps (ticket fields, notifications) | None |
| A shared guide outside the repository | A [named path](Global-instructions#named-paths), never a machine path |

A company or project plugin adds its own rules on top, without editing `kings-core`.
