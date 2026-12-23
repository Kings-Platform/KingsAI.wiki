# Install and updates

#### Index

- [Install](#install)
- [Update](#update)
- [Auto-update](#auto-update)

## Install

```bash
# Add the marketplace (or a local clone, to edit plugins in place)
claude plugin marketplace add Kings-Platform/KingsAI

# Install a plugin — user scope: every project on this machine
claude plugin install kings-core@kingsai --scope user
```

| Scope | Where it applies | Setting |
|---|---|---|
| `user` | Every project on the machine | `~/.claude/settings.json` |
| `project` | Everyone in a repo | `<repo>/.claude/settings.json` |
| `local` | Only you, in a repo | `<repo>/.claude/settings.local.json` |

Components are namespaced by plugin: the agent is `kings-core:docs-sync`.

## Update

Installed plugins are **copied to a cache, pinned to a commit** — editing the source changes
nothing until an update:

```bash
# From GitHub: fetch the marketplace, then update the plugin
claude plugin marketplace update kingsai
claude plugin update kings-core@kingsai

# From a local clone: commit, then update — it takes the commit checked out, even on a branch
claude plugin update kings-core@kingsai
```

> [!NOTE]
> An update applies to new sessions — restart the running ones.

## Auto-update

`/plugin` → Marketplaces → kingsai → Enable auto-update (or `"autoUpdate": true`
in the marketplace's `extraKnownMarketplaces` entry). Claude Code then checks once per session and
says "Plugin updated · Run /reload-plugins to apply" when there is a new version.

With [KingsScript](https://github.com/Kings-Platform/KingsScript), `kings ai-update` does all of it,
and its daily checkup runs it by itself — skipping a local clone that isn't clean and on its
default branch.
