# kings-career

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)
[![Version](https://img.shields.io/badge/version-1.0.0-orange)](https://github.com/Kings-Platform/KingsAI/releases/tag/kings-career-1.0.0)

</br>

Job search as an **operation**: a posting link comes in; a screened, applied and recorded result comes out, with the human only where the human is needed.

Everything personal lives **outside** the plugin, in the candidate's profile, found through the named path `CAREER_PROFILE`. The plugin holds the procedures; the profile holds the facts, the rules, the texts and the pipeline. Point the name at another profile and the same plugin serves another person.

Source: [`plugins/kings-career`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-career).

#### Index

- [Setup](#setup)
- [Why](#why)
- [Flow](#flow)
- [Components](#components)
- [AI autonomy](#ai-autonomy)
- [The profile](#the-profile)

## Setup

```bash
claude plugin install kings-career@kingsai --scope user
cp -r <KingsAI>/plugins/kings-career/profile-template ~/.kings-ai/career
# fill the profile; a skill that hits an empty setting asks, it never guesses
```

### Requirements

| Requirement | Used for | Notes |
|---|---|---|
| ![Claude in Chrome](https://img.shields.io/badge/Claude_in_Chrome-D97757?logo=claude&logoColor=white) | LinkedIn, ATS forms, reading postings | Logged in with the candidate's accounts; the agents name its tools explicitly |
| ![Gmail connector](https://img.shields.io/badge/Gmail_connector-EA4335?logo=gmail&logoColor=white) | Inbox triage, recruiter threads | Read-only: sending never goes through it, since it can't attach the CV |
| A local send-email command | Application emails | Must attach a file (the CV). The profile index names the command; email connectors can't attach |

## Why

A job search run with an AI assistant has:

- **Volume:** dozens of postings a week, each on a different channel
- **Rules:** how to present yourself, what never to say, salary bands
- **State:** where you applied, who was contacted, what's pending with you
- **External limits:** weekly invitation caps, browser permissions, CAPTCHAs

Kept in the conversation, that gets lost at the first context compaction and costs tokens on every posting. The plugin separates:

| Layer | Lives in | Public? |
|---|---|---|
| **Engine** — skills, agents, playbooks | the plugin | yes |
| **Profile** — facts, rules, answers, templates | `CAREER_PROFILE` | no |
| **State** — the pipeline | the profile | no |

## Flow

```mermaid
flowchart TD
    L[Posting link] --> S[job-screener agent]
    S -->|card| I[job-intake skill]
    I --> D{Already in the pipeline?}
    D -->|yes| STOP[Report, stop]
    D -->|no| F{Fit by rules.md?}
    F -->|red flag| SHOW[Show the card, wait]
    F -->|skip rule| X[Discard with the reason]
    F -->|ok| R{Channel}
    R -->|ATS form| A[ats-apply skill] --> FF[form-filler agent]
    R -->|email address| E[application-email skill]
    R -->|DM me / none| O[linkedin-outreach skill]
    FF --> K[pipeline-keeper agent]
    E --> K
    O --> K
    X --> K
    I -. author not connected .-> O
    K --> ROW[One row in the pipeline]
```

The user sees **one line per link**, plus what only they can do.

## Components

| Component | Type | What it does | Stops for the user when |
|---|---|---|---|
| `job-intake` | ![Skill](https://img.shields.io/badge/skill-blue) | Entry point for a posting link: screen, duplicate check, fit by the rules, route, record | Red flag; seniority gap with `ask first`; a channel the user must click (Easy Apply) |
| `ats-apply` | ![Skill](https://img.shields.io/badge/skill-blue) | Resolves every answer from the profile, hands the form to `form-filler` with the platform playbook, records | A question with no answer in the bank; a blocked platform |
| `application-email` | ![Skill](https://img.shields.io/badge/skill-blue) | Template in the posting's language, CV attached, sent through the profile's own command | Red flag |
| `linkedin-outreach` | ![Skill](https://img.shields.io/badge/skill-blue) | Invitation with note or DM from the templates; counts the weekly budget; queues the rest | Never sends past the budget |
| `reply-drafter` | ![Skill](https://img.shields.io/badge/skill-blue) | Reply to a recruiter in the profile's tone | Always — shown before sending |
| `inbox-triage` | ![Skill](https://img.shields.io/badge/skill-blue) | Classifies recent email (rejection, confirmation, process, action for the user, noise); updates the pipeline | Activation links, replies |
| `interview-prep` | ![Skill](https://img.shields.io/badge/skill-blue) | Topics, STAR stories with numbers, audio scripts, platform rules | Always — prepares, never performs |
| `job-screener` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Reads a posting or post (follows the redirect) → structured card. Read-only browser | Login walls |
| `form-filler` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | One ATS form, start to submit, from a playbook and resolved answers | Account, login, CAPTCHA, document numbers, unanswered questions |
| `pipeline-keeper` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | The only writer of the pipeline; duplicate check before adding | A Notion pipeline (not supported yet) |

### Platform guides (ATS)

One guide per applicant tracking system (Greenhouse, Lever, Workday…), kept as a playbook under [`skills/ats-apply/playbooks/`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-career/skills/ats-apply/playbooks). Each one holds:

- **What works:** selectors, input technique per control
- **What breaks:** autofill traps, hidden option lists, cookie banners
- **What stays with the user:** account, CAPTCHA, document numbers

The folder is the list of supported platforms. A platform without a playbook falls back to the generic one. After each form, the `form-filler` returns `notes` and the skill folds them back into the playbook, so the next form on that platform is cheaper.

## AI autonomy

| Action | Default |
|---|---|
| Read a posting, decide the route, record it | Automatic |
| Submit an application (form or email) | Automatic once the profile grants it; otherwise show first |
| Invitation with the standard note | Automatic, within the weekly budget |
| Reply to a recruiter | Draft shown first, always |
| Create an account, log in, solve a CAPTCHA, type a document number | Always the user |
| Technical test, audio, video, interview | Always the user — the plugin prepares, never impersonates |
| Salary outside the answer bank | Ask |
| Work around a blocked tool or a platform limit | Never — report and queue |

The profile's `rules.md` overrides the defaults per candidate, except the two ethical lines: replies are always shown, and tests are never taken by the AI.

## The profile

The named path `CAREER_PROFILE` points to the profile's index; the default is `~/.kings-ai/career/README.md`, and any other location works through an override in `~/.kings-ai/paths.md`. The shape is the contract:

```
<profile>/
├── README.md      index + settings: languages, CV paths, send-email command, pipeline, invitation budget
├── facts.md       external version of who you are; an "Internal" section for what must never leak
├── rules.md       presentation, never-say, targeting, outreach, red flags, autonomy overrides
├── answers.md     the form answer bank
├── templates/     invite / dm / email / cover letter / relocation, per language; its README maps each text to its source (a file here, or a doc elsewhere)
└── pipeline.md    applications, outreach, queue (or a pointer to a pre-existing log)
```

One text, one source: a candidate who keeps the texts in a doc points the templates index there, and the skills read them from it every time, with no local copy. When the source can't be read, the skill stops.

The template ships in the plugin: [`profile-template/`](https://github.com/Kings-Platform/KingsAI/tree/main/plugins/kings-career/profile-template). Skills **read** it and never copy it: a rule lives in one place.
