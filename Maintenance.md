# Maintenance

How the repository is organized and how a change gets in and out.

## Structure

| Path | What it is |
|---|---|
| [`.claude-plugin/marketplace.json`](https://github.com/Kings-Platform/KingsAI/blob/main/.claude-plugin/marketplace.json) | The marketplace — lists every plugin |
| `plugins/<name>/.claude-plugin/plugin.json` | A plugin's manifest |
| `plugins/<name>/agents/` | Subagents, one `.md` each |
| `plugins/<name>/skills/<skill>/SKILL.md` | Skills |
| [`claude-md/`](https://github.com/Kings-Platform/KingsAI/tree/main/claude-md) | Always-on instructions, linked into `~/.claude/` |
| [`install/`](https://github.com/Kings-Platform/KingsAI/tree/main/install) | Links the instructions and the path defaults, and creates the two private files from [`personal.example.md`](https://github.com/Kings-Platform/KingsAI/blob/main/install/personal.example.md) and [`paths.example.md`](https://github.com/Kings-Platform/KingsAI/blob/main/install/paths.example.md) |

## Adding to a plugin

- **Skill:** `plugins/<plugin>/skills/<name>/SKILL.md`, with `name` and a `description` that says
  when to use it — the description is what triggers it
- **Agent:** `plugins/<plugin>/agents/<name>.md`, with `name`, `description` and `tools`
- **Plugin:** a folder under `plugins/` with `.claude-plugin/plugin.json`, plus its entry in
  `marketplace.json`
- Nothing that names a company, client or person — that goes to a private marketplace
- The site documents it from these files. Write a [guide](#editing-the-guides) only for what they cannot tell

## Validating

```bash
# Manifests
claude plugin validate .
claude plugin validate plugins/kings-core

# Install in a throwaway config, so the real ~/.claude stays untouched
export CLAUDE_CONFIG_DIR="$(mktemp -d)"
claude plugin marketplace add ./KingsAI
claude plugin install kings-core@kingsai --scope user
claude plugin list
```

## CI and releases

- Every PR runs `claude plugin validate --strict`, the KingsActions `plugin-lint` and a workflow audit; the PR title carries the release type (`[MINOR] Title`, `MAJOR|MINOR|PATCH|NONE`, or the `no-version` label).
- On merge to `main`, each changed plugin gets its own release, tagged `x.y.z-<suffix>` (`core`, `general`, `swift`, `workspace`); one bot commit writes the `plugin.json` versions and `RELEASES.md`.
- The plugin eval runs inside `pr.yml` when a ready PR changes a plugin; `eval.yml` runs it by hand. It spends Claude subscription quota.
- After a release, `site-publish` builds this site with [Agents Atlas](https://github.com/Kings-Products/agents-atlas). It includes the current `main` of KingsCareer.

## Editing the guides

The guides are the pages of the [wiki](https://github.com/Kings-Platform/KingsAI/wiki). `_Sidebar.md` gives their names and order,
and a page that is not in it stays out of the site.

- Push the change to the branch `pr-<PR number>` of `KingsAI.wiki.git`, never to `master`. When the pull request
  merges, `wiki-sync` publishes the branch and deletes it.
- The next release updates the site. To publish without one, run `site-publish` by hand.

Build it on your machine:

```bash
pip install "agents-atlas~=0.2.0"
git clone https://github.com/Kings-Platform/KingsAI.wiki.git ../KingsAI.wiki
DOCS_WIKI=../KingsAI.wiki .github/scripts/build-site.sh
```
