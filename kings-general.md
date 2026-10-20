# kings-general

General-purpose utilities — small tools that belong to no project and no workflow. They carry no project paths and read no named path; the heavy lifting is a [KingsScript](https://github.com/Kings-Platform/KingsScript) command, and the plugin adds the judgment around it.

Source: [`plugins/kings-general`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-general).

#### Index

- [Components](#components)
- [Flow](#flow)
- [Requirements](#requirements)

## Components

| Component | Type | What it does |
|---|---|---|
| `site-icon` | ![Skill](https://img.shields.io/badge/skill-blue) | Saves the icon a site shows in the browser tab as a transparent PNG: resolves site, folder and size, runs several sites in parallel |
| `site-icon-fetcher` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Runs `kings site-icon`, looks at the PNG and, when it's blank, a plain shape, tiny or a platform default, tries the site's other icon candidates |
| `remote-session` | ![Skill](https://img.shields.io/badge/skill-blue) | Opens a Claude Code session that keeps running in tmux with Remote Control on, new or resumed: resolves name, folder and session id, runs `kings ai-session`, reports how to attach |

## Flow

> [!NOTE]
> "Get this site's tab icon as PNG."

```mermaid
flowchart TD
    A[Site URL] --> B[site-icon skill: site, folder, size]
    B --> C[site-icon-fetcher agent]
    C --> D[kings site-icon: SVG first, then PNG by size, ICO, /favicon.ico]
    D --> E{Agent looks at the PNG}
    E -->|good| F[Path, size and source]
    E -->|blank, plain, tiny| G[kings site-icon --list / --source: other candidates]
    G --> F
```

A remote session ("open another session called X") needs no agent: the skill resolves the name, the folder and whether to `--resume`, and `kings ai-session` starts it, refusing a name that's already running.

The order of candidates follows what a browser tab shows. A raster icon is never upscaled: when a site publishes only 48 px, the PNG is 48 px and the report says so. An SVG is rendered by a browser engine (Chrome or `rsvg-convert`), since ImageMagick's own renderer drops gradients.

## Requirements

| Tool | Why |
|---|---|
| KingsScript (`kings`) | The `site-icon` and `ai-session` commands |
| tmux | Keeps a remote session alive (`remote-session`) |
| ImageMagick | Raster conversion, ICO frames |
| Chrome or `rsvg-convert` | SVG rendering |
