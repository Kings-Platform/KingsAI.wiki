# kings-career

Job search as an **operation**: a posting link comes in; a screened, applied and recorded
result comes out, with the human only where the human is needed.

Everything personal lives **outside** the plugin, in the candidate's profile, found through the
named path `CAREER_PROFILE` (default `~/.kings-ai/career/README.md`). The plugin holds the
procedures; the profile holds the facts, the rules, the texts and the pipeline. Point the name
at another profile and the same plugin serves another person.

> Status: branch `feature/kings-career`, [PR #8](https://github.com/Kings-Platform/KingsAI/pull/8).

## Why

A job search run with an AI assistant has volume (dozens of postings a week, each on a
different channel), rules (how to present yourself, what never to say, salary bands), state
(where you applied, who was contacted, what's pending with you) and external limits (weekly
invitation caps, browser permissions, CAPTCHAs). Kept in the conversation, that gets lost at
the first context compaction and costs tokens on every posting. The plugin separates:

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
| `job-intake` | Skill | Entry point for a posting link: screen, duplicate check, fit by the rules, route, record | Red flag; seniority gap with `ask first`; a channel the user must click (Easy Apply) |
| `ats-apply` | Skill | Resolves every answer from the profile, hands the form to `form-filler` with the platform playbook, records | A question with no answer in the bank; a blocked platform |
| `application-email` | Skill | Template in the posting's language, CV attached, sent through the profile's own command | Red flag |
| `linkedin-outreach` | Skill | Invitation with note or DM from the templates; counts the weekly budget; queues the rest | Never sends past the budget |
| `reply-drafter` | Skill | Reply to a recruiter in the profile's tone | Always — shown before sending |
| `inbox-triage` | Skill | Classifies recent email (rejection, confirmation, process, action for the user, noise); updates the pipeline | Activation links, replies |
| `interview-prep` | Skill | Topics, STAR stories with numbers, audio scripts, platform rules | Always — prepares, never performs |
| `job-screener` | Agent | Reads a posting or post (follows the redirect) → structured card. Read-only browser | Login walls |
| `form-filler` | Agent | One ATS form, start to submit, from a playbook and resolved answers | Account, login, CAPTCHA, document numbers, unanswered questions |
| `pipeline-keeper` | Agent | The only writer of the pipeline; duplicate check before adding | A Notion pipeline (not supported yet) |

### ATS playbooks

One file per platform under `skills/ats-apply/playbooks/`: what works (selectors, input
technique), what breaks (autofill traps, hidden option lists, cookie banners), what stays with
the user. Greenhouse, Lever, Ashby, Workday, Workable, SmartRecruiters, InHire, Gupy, Zoho
Recruit, SuccessFactors, Oracle Cloud, plus a generic one. The `form-filler` returns `notes`
after each form; the skill folds them back into the playbook.

## Autonomy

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

The profile's `rules.md` overrides the defaults per candidate, except the two ethical lines:
replies are always shown, and tests are never taken by the AI.

## The profile

```
~/.kings-ai/career/
├── README.md      index + settings: languages, CV paths, send-email command, pipeline, invitation budget
├── facts.md       external version of who you are; an "Internal" section for what must never leak
├── rules.md       presentation, never-say, targeting, outreach, red flags, autonomy overrides
├── answers.md     the form answer bank
├── templates/     invite / dm / email / relocation, per language, with placeholders
└── pipeline.md    applications, outreach, queue (or a pointer to a pre-existing log)
```

The template ships in the plugin:
[`profile-template/`](https://github.com/Kings-Platform/KingsAI/tree/feature/kings-career/plugins/kings-career/profile-template).
Skills **read** it and never copy it: a rule lives in one place.

## Setup

```bash
claude plugin install kings-career@kingsai --scope user
cp -r <KingsAI>/plugins/kings-career/profile-template ~/.kings-ai/career
# fill the profile; a skill that hits an empty setting asks, it never guesses
```

Needs a browser tool the user is logged into (Claude in Chrome) for LinkedIn and ATS forms, and
a local command that can send an email with an attachment.

Source: [`plugins/kings-career`](https://github.com/Kings-Platform/KingsAI/tree/feature/kings-career/plugins/kings-career).
