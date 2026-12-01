# WorkRadar

An AI-powered morning brief for engineering managers. In one screen it answers four questions that normally take a tour of Slack, Jira, GitHub and Gmail:

- **Top work today**: what matters most, ranked
- **What happened**: what shipped or closed since yesterday
- **Needs attention**: direct asks and escalations waiting on the manager
- **Who is blocked**: people stuck, on what, and for how long

**Live demo:** https://claude.ai/artifact/EpDMTmmbDHodf8tT8L7h8R

> Mock data is used, as allowed by the assignment brief. No backend or live integrations.

## Features

| Area | What it does |
| --- | --- |
| Dashboard | AI daily summary, four status cards, top 8 of the priority feed |
| AI daily summary | "Refresh brief" asks Claude for a 4-sentence brief; a rule-based quick summary is the fallback |
| Priority feed | Every open item ranked by an explainable score, with reason tags, source badges and filters |
| Item detail | Slide-over drawer: why it ranks where it does, linked items in other tools, timeline, "Suggest next step" (AI) |
| Actions | Assign (with each person's open load), Mark done, Snooze (1 hour, tomorrow, next week), all with Undo |
| Search | Keyword search plus filters for person, source and status, including done and snoozed items |
| Blocked people | Blocked items grouped by person |
| Empty and error states | "Preview states" in the sidebar switch to a Jira sync failure or an all-clear day |
| Ask WorkRadar (AI agent) | Chat assistant in the bottom-right corner that answers questions and can assign, mark done, snooze or open items |

## How to run

No build step and no dependencies. Download or clone the repository and open `index.html` in a browser.

The AI features (AI brief, "Suggest next step", Ask WorkRadar) use Claude through the hosting runtime of Claude artifacts, so they work in the live demo when signed in to Claude. Opened locally, the app falls back to its built-in quick summary and fixed answers; everything else works the same.

## Project structure

The whole app is one self-contained file, so it runs anywhere with no build step:

| Part of `index.html` | What it holds |
| --- | --- |
| `<style>` | Styles from the Google Stitch design: colors, type, cards, feed, drawer, assistant, dark theme |
| HTML | Sidebar, header, views, detail drawer, dialogs, Ask WorkRadar panel |
| `<script>` | Mock data (30 items, 8-person team, 4 tools), ranking, views, actions with undo, AI brief, Ask WorkRadar agent |

## How ranking works

The score is rule-based so every rank can be explained:

| Signal | Points |
| --- | --- |
| P1 severity / P2 severity | +25 / +10 |
| Build failing on main | +20 |
| Blocked | +25, plus up to +15 for how long |
| Overdue / due today / due tomorrow | +30 / +20 / +10 |
| Waiting on the manager | +15 |

AI writes the summaries and reasons over linked items; it does not set the score.

## Where AI was used and what was modified

| Step | AI tool | What AI generated | What was modified manually |
| --- | --- | --- | --- |
| Research | Claude (deep research) | Competitor and pain-point report across 25+ tools | Repositioned the product from "AI summary" to "what is stuck or waiting on someone" |
| PRD | Claude | First draft of all PRD sections | *Add your edits* |
| UI design | Google Stitch | Visual system, dashboard, feed, detail drawer, empty state, HTML export | Chose Stitch over Claude's first radar-style design |
| App | Claude | Full app code, mock data, ranking rules, actions, AI features | Kept real logic where Stitch's export was static (computed scores, assignee picker, snooze options, undo); kept the PRD's data story; fixed issues found in testing |
| In-app AI | Claude | Daily brief, next-step suggestions, Ask WorkRadar answers and actions | Prompts restricted to the app's data, with plain-text output and a no-AI fallback |

*Add any further changes you made yourself here.*

Full details are in the AI Workflow document (PDF) submitted with this repository.

## Key trade-offs

- **Rule-based ranking over LLM ranking:** explainable and trustworthy.
- **Mock data over live integrations:** focus on product decisions; allowed by the brief.
- **AI on click over AI on load:** no consent prompt or cost on every visit, with instant fallback.
- **No individual productivity scores:** avoids the product feeling like surveillance.

## Future improvements

- Read-only integrations with Slack, Jira, GitHub and Gmail, with a backend (for example Supabase) for login, storage and scheduled syncs
- Cross-source linking with a precision benchmark for "blocked" flags
- Nudge the developer before escalating to the manager
- 9 AM Slack digest, director rollup across teams, tracking blocked AI coding agents
