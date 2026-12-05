# Architecture

This repository is a native **Hermes Profile Distribution**. Installing it
creates (or updates) a persistent Hermes profile named `setter`: an employee
with its own configuration, memory, sessions and skills that survives across
chats and reports to the coach's Executive Assistant.

## Layers

| Layer | Files | Job |
| --- | --- | --- |
| Distribution manifest | `distribution.yaml` | Name, version, license, Hermes version floor, and the exact list of files the distribution owns |
| Routing metadata | `profile.yaml` | Display name and the description the Executive Assistant and the Kanban orchestrator read to decide what to assign here |
| Identity | `SOUL.md` | Who the employee is, its rules, its team, and the report every task ends with |
| Configuration | `config.yaml` | Safe defaults: approvals before memory or skill writes, no auto-approved subagents |
| Skills | `skills/coaching-hive/` | One folder per skill, each with its trigger, steps and never-do list |
| Templates | `templates/` | The report to the Executive Assistant and the incoming task brief |

Everything else (`README.md`, `docs/`, `share-brain.sh`, `CHANGELOG.md`) is for
people and never ships into the installed profile.

## Distribution-owned vs coach-owned

`distribution_owned` in the manifest is the full list of what `hermes profile
update setter` may replace. Everything the coach owns stays:

- `.env`, keys and connected accounts
- memories and sessions
- the second brain (`~/second-brain`, shared across profiles by `share-brain.sh`)
- config overrides
- any skill outside `skills/coaching-hive/`

## Control flow

```
Coach ──chat──▶ Executive Assistant ──Kanban card──▶ setter worker
                        ▲                              │
                        └──── kanban_complete(report) ─┘
Coach ──direct chat──▶ setter ──report at the end of the reply──▶ Coach ──paste──▶ Executive Assistant
```

1. Work arrives as a Kanban card with a brief, or as a direct chat message.
2. `second-brain-check` makes sure the facts are there.
3. The matching skill drafts; nothing is sent.
4. The reply ends with the report (`templates/report-to-executive.md`), which
   is also the card's result when the work came through Kanban.
