# Global instructions

Optional: a plugin works without them. They add the author's working rules to every session, and the
**named paths** that tell the skills where your own guides are.

#### Index

- [Install them](#install-them)
- [Named paths](#named-paths)
- [Only the named path, in your own CLAUDE.md](#only-the-named-path-in-your-own-claudemd)

## Install them

Plugins can't carry always-on instructions, so [`claude-md/global.md`](https://github.com/Kings-Platform/KingsAI/blob/main/claude-md/global.md) is
linked as the user's `CLAUDE.md`. It imports three files from `~/.kings-ai/`, outside this repo:

| File | What it holds |
|---|---|
| `~/.kings-ai/personal.md` | Personal context — who you are, how you like to work. Private |
| `~/.kings-ai/paths.default.md` | A link to [`claude-md/paths.md`](https://github.com/Kings-Platform/KingsAI/blob/main/claude-md/paths.md), the named-path **defaults** |
| `~/.kings-ai/paths.md` | This machine's **path overrides** — see [Named paths](#named-paths). Private |

```bash
# Links ~/.claude/CLAUDE.md to global.md (a previous real file is kept as a dated .bak), links the
# path defaults as ~/.kings-ai/paths.default.md and creates the two private files from their
# templates, if missing. Safe to run again
./KingsAI/install/install.sh
```

Move what's personal from the `.bak` into `personal.md` — the template says what goes where.

## Named paths

Skills cite a **name** instead of a path. Each value points to an **index** (`README.md` /
`index.md`) that maps the pages behind it.

| File | Role |
|---|---|
| [`claude-md/paths.md`](https://github.com/Kings-Platform/KingsAI/blob/main/claude-md/paths.md) | **Defaults** — every name, pre-mapped to its original source. Ships with the repo |
| `~/.kings-ai/paths.md` | **Overrides** — only the names that differ on this machine; each becomes the standard for its name |

**Order, topic by topic:** the override is the standard and wins on what it covers; conventions
the project's `AGENTS.md` or `CLAUDE.md` points to fill its gaps; the default fills what's left —
and is the standard when there's no override. `global.md` holds only this rule and imports both
files (the defaults through the link `~/.kings-ai/paths.default.md`, created by the install).

A work machine pointing the Swift skills to the company's own guide:

```markdown
| Name | Path |
|---|---|
| `SWIFT_STYLE_GUIDE` | `~/Repos/docs/StyleGuide/README.md` |
| `SWIFT_UNIT_TESTS` | `~/Repos/docs/StyleGuide/unit-tests/README.md` |
```

A source whose file doesn't exist on this machine is skipped and the next one applies; when
nothing resolves, Claude asks — it never guesses another location. New name: add it to
`claude-md/paths.md` with its default.

## Only the named path, in your own `CLAUDE.md`

You don't have to adopt `global.md` (the author's working rules) to use a plugin. Keep your
`CLAUDE.md` and add the names you need, with the same table shape:

```markdown
## Named paths

Skills cite a name instead of a path; each value is the index of what the name maps.

| Name | Path |
|---|---|
| `SWIFT_STYLE_GUIDE` | `~/Repos/docs/StyleGuide/README.md` |
```

That is the whole route: the skills read the name from the instructions in context.
`install.sh` stays for whoever wants `global.md`; it respects `CLAUDE_CONFIG_DIR`, so the route can
be tried in a throwaway config too.
