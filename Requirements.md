# Requirements

What a skill needs besides Claude Code. Install only what the skills you use ask for.

## kings-core

| Tool | For |
|---|---|
| [KingsScript](https://github.com/Kings-Platform/KingsScript) (`kings`) | `fig-layout` |
| GitHub CLI (`gh`), signed in | `code-review-analysis`, `docs-sync` |

## kings-general

| Tool | For |
|---|---|
| [KingsScript](https://github.com/Kings-Platform/KingsScript) (`kings`) | `site-icon`, `remote-session`, `chrome-history`, `disk-cleanup`, `open-design` |
| macOS, with Full Disk Access for the app that runs Claude | `disk-cleanup`: without it, macOS repeats the "data from other apps" pop-up |
| tmux | `remote-session` |
| Notion CLI (`ntn`), authenticated | `notion-manage`: API writes and the check of a written page |
| Claude in Chrome extension | `chrome-history` (Google account), `notion-automations`, `strava-web`, `whatsapp-web` |
| ImageMagick, and Chrome or `rsvg-convert` | `site-icon`: ImageMagick alone drops the gradients of an SVG |

## kings-swift

| Need | For |
|---|---|
| `SWIFT_STYLE_GUIDE` and `SWIFT_UNIT_TESTS`, [named paths](Global-instructions#named-paths) | Your code style and unit test guides |
| `kings-core`, installed next to it | The style review of a whole diff (`pre-review`) |

## kings-workspace

| Need | For |
|---|---|
| `KINGS_BOARD`, a [named path](Global-instructions#named-paths) | A board profile: a README for people and the `board.json` that the script reads |
| The tool that the profile names | For a Notion board, the `ntn` CLI and `kings-general` |
| GitHub CLI (`gh`), signed in | `git-delivery` |
| Python 3 | `board` |
| [KingsScript](https://github.com/Kings-Platform/KingsScript) (`kings`), Python 3.10+ and the [draw.io desktop app](https://github.com/jgraph/drawio-desktop/releases) | `user-flow` |

## kings-career

Listed in [its own repository](https://github.com/Kings-Products/KingsCareer#requirements).
