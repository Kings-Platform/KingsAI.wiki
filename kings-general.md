# kings-general

General-purpose utilities — small tools that belong to no project and no workflow. They carry no project paths and read no named path; the heavy lifting is a [KingsScript](https://github.com/Kings-Platform/KingsScript) command or a script shipped with the skill, and the plugin adds the judgment around it.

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
| `remote-session` | ![Skill](https://img.shields.io/badge/skill-blue) | Opens a Claude Code session that keeps running in tmux with Remote Control on, new or resumed: resolves name, folder and session id, runs `kings ai-session`, reports how to attach. Brings the recorded sessions back with `kings ai-resume --restart` (gone → started again on their conversation; idle after a sign-in expired → restarted; busy → left alone), and `--forget` turns off one the user closed for good |
| `notion-manage` | ![Skill](https://img.shields.io/badge/skill-blue) | How to write to Notion so it renders: the connector's Markdown syntax that works, the API through the `ntn` CLI (properties, status, select options, file uploads, trash), and `check_markup.py`, which reads a page back and flags blocks saved as literal text. Loaded before any Notion write, by any workflow |
| `whatsapp-web` | ![Skill](https://img.shields.io/badge/skill-blue) | How to find a contact and send an approved message on WhatsApp Web through Claude in Chrome: the right browser profile, a chat by number or exact contact name, shift+Enter between paragraphs, a check before sending, back to the previous browser. Which account the AI may use stays in your personal notes |
| `chrome-history` | ![Skill](https://img.shields.io/badge/skill-blue) | Clears chosen sites and subjects from Chrome history in both places that hold it: the local profile (`kings chrome history-clean`, dry run first, Chrome closed only after the user agrees) and the Google account's My Activity, which is what the phone shows (only after an explicit yes, since it can't be undone). The terms come from the user each time and are never stored or reported: the report carries counts only |
| `disk-cleanup` | ![Skill](https://img.shields.io/badge/skill-blue) | Finds what fills a Mac's disk and frees space: checks Full Disk Access first, explains the items in three groups (safe, your decision, don't touch), deletes only the numbers you pick and shows the free space before and after |
| `google-calendar` | ![Skill](https://img.shields.io/badge/skill-blue) | How a script or scheduled job lists, creates and deletes Google Calendar events with `kings calendar`, as a service account that only reaches the calendars shared with it; when the connector is enough instead, and how to add a calendar |
| `disk-scanner` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet, read-only. Runs `kings disk scan`, looks closer at the big items and returns them classified, with how each comes back and what blocks its deletion |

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

A remote session ("open another session called X") needs no agent: the skill resolves the name, the folder and whether to `--resume`, and `kings ai-session` starts it, refusing a name that's already running. Every session it starts is recorded, so "bring the remotes back" needs no input: `kings ai-resume --restart` — after checking `claude auth status`, since a restart can't reconnect a signed-out machine.

Notion writes need no agent either: `notion-manage` is the mechanics every Notion-writing workflow loads, and a write counts as done only after `check_markup.py` comes back clean.

Clearing history takes two passes because the same history lives in two places: the local database (needs Chrome closed) and the Google account, which synced devices read. The skill runs the local pass with a dry run first, then asks before touching the account, where deletion is immediate. `kings chrome history-clean` is an action of the `chrome` command in [KingsScript](https://github.com/Kings-Platform/KingsScript); the patterns to remove are yours and stay in `$KINGS_HISTORY_PATTERNS` (default `$KINGS_HOME/history-clean.txt`), never in a repo. Further Chrome actions can join it under the same keyword.

Disk cleanup starts with a permission. Without Full Disk Access for the app that runs Claude, macOS repeats the "data from other apps" pop-up even after Allow, so the skill asks for it once, up front, or leaves those places out and says so. The measuring is `kings disk`, read-only; its known places are rows of [`places.tsv`](https://github.com/Kings-Platform/KingsScript/blob/main/Scripts/Mac/Disk/places.tsv): group, path, what it is and how it comes back. Learned a new one? Add a row. Cloud folders are never deleted, since that removes the files from the cloud too.

The order of candidates follows what a browser tab shows. A raster icon is never upscaled: when a site publishes only 48 px, the PNG is 48 px and the report says so. An SVG is rendered by a browser engine (Chrome or `rsvg-convert`), since ImageMagick's own renderer drops gradients.

## Requirements

| Tool | Why |
|---|---|
| KingsScript (`kings`) | The `site-icon`, `ai-session` and `ai-resume` commands, `chrome history-clean` (`chrome-history`) `disk` (`disk-cleanup`) and `calendar` (`google-calendar`) |
| macOS, with Full Disk Access for the app that runs Claude | Measuring every folder without repeated pop-ups (`disk-cleanup`) |
| Google Cloud service account, key in the Keychain (`KINGS_CALENDAR_SA`) | Unattended calendar access (`google-calendar`); setup in the `kings calendar` README |
| tmux | Keeps a remote session alive (`remote-session`) |
| Notion CLI (`ntn`), authenticated | API writes and the markup checker (`notion-manage`) |
| Claude in Chrome extension | The Google account pass (`chrome-history`) |
| ImageMagick | Raster conversion, ICO frames |
| Chrome or `rsvg-convert` | SVG rendering |
