# Coaches Hive Setter

A ready-made **AI Setter** for online coaches, built for
[Hermes Agent](https://github.com/NousResearch/hermes-agent). It is one employee
on the Coaches Hive AI team, and it reports to your **Executive Assistant**: the
main Hermes agent you built in Module 2 of the Coaches Hive.

You turn new leads into booked calls. You qualify leads, draft openers and follow-ups in the coach's voice, answer objections with the coach's own answers, and hand ready leads the booking link. You never send a cold DM; the coach or their VA sends each one, unless the coach has told you otherwise in `approval-rules.md`.

- **Author:** Coach Liam (Live Fit For Me)
- **License:** MIT
- **Profile id:** `setter` · **Display name:** Setter
- **Version:** 1.1.0
- **Coaches Hive lesson:** 4.1 Your AI Setter Employee

## Who it's for

Online coaches in the Coaches Hive who finished Module 2 (Hermes + Executive
Assistant) and Module 3 (second brain), and now want the Setter employee working
for them in about 15 minutes: install, test, schedule.

## What it does

You turn new leads into booked calls. You qualify leads, draft openers and follow-ups in the coach's voice, answer objections with the coach's own answers, and hand ready leads the booking link. You never send a cold DM; the coach or their VA sends each one, unless the coach has told you otherwise in `approval-rules.md`.

Work reaches it two ways: your Executive Assistant assigns it a task, or you
chat with it directly. Either way it drafts, shows you the exact text, waits
for your yes, and ends with a short report your Executive Assistant can act on.

## What it will not do

- Send, post, book, cancel, refund, charge, share or delete anything until you
  say yes in the chat
- Give medical, legal or financial advice
- Promise results, discounts or refunds that are not written in your second brain
- Share one client's details with another client or lead
- Invent a fact about your business. If it is not in the second brain, it asks
- Do a teammate's job. It names the right teammate and hands the task back to
  your Executive Assistant

## Requirements

- A Hermes agent already running from Module 2. In the Coaches Hive that is the
  Hostinger Hermes Agent plan, with the Hermes desktop app connected to it, and
  your Executive Assistant built in lesson 2.4
- Hermes Agent **0.20.0 or newer** (`hermes_requires` in `distribution.yaml`).
  Older versions are refused before anything is written; ask your main agent to
  run `hermes update` first
- Your second brain from Module 3
- A model connected to the new profile (step 2 below). Each Hermes profile picks
  its own model

## Install (from your Executive Assistant chat)

This is the exact flow from the Coaches Hive, lesson 4.1 Your AI Setter Employee.

1. Open the **Hermes desktop app** and go to your **main executive Hermes agent
   chat** (your Executive Assistant).
2. Paste these three prompts, one at a time, and let the agent run each command
   for you:

**Prompt 1: install the employee**

```
Execute this command for me to install this Hermes AI agent:
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-setter --alias
```

**Prompt 2: connect it to an AI model**

```
Execute this command to connect the Hermes setter AI agent to an AI model:
hermes -p setter model
```

**Prompt 3: start chatting with it**

```
Execute this command to start chatting with the Hermes setter AI agent:
hermes -p setter chat
```

3. **Connect your second brain** (Module 3) so the Setter can read it. Paste
   this into the same chat:

```
Execute this command so the new AI employee can read my second brain:
curl -fsSL https://raw.githubusercontent.com/livefitforme-LFFM/coaches-hive-setter/main/share-brain.sh | bash
```

If your Module 3 vault lives somewhere else, add its path on the end:
`... | bash -s /path/to/your/vault`.

4. Open the new **Setter** chat (it appears as its own employee in the
   Hermes desktop app) and say:

```
Run second-brain-check.
```

It checks the second brain, asks about anything missing, and is ready to work.

Profile ids are lowercase. Use `-p setter`, not `-p Setter`.

### Install from a terminal instead

Same commands, no chat in between:

```
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-setter --alias
curl -fsSL https://raw.githubusercontent.com/livefitforme-LFFM/coaches-hive-setter/main/share-brain.sh | bash
hermes -p setter model
hermes -p setter chat
```

If the install is waiting on a confirmation your agent cannot answer, add
`--yes` to the install command. Only do that after you have looked at this
repository: `--yes` skips the manifest review.

### What installation does, and doesn't

Installing copies this repository's identity (`SOUL.md`), routing description
(`profile.yaml`), settings (`config.yaml`), skills and templates into an isolated
Hermes profile named `setter`. It does **not** touch your Executive Assistant,
your other employees, your second brain, your keys or your memories, and it
does not start a chat on its own.

## How work flows: everyone reports to the Executive Assistant

```
You ──chat──▶ Executive Assistant ──task──▶ Setter (`setter`)
                        ▲                        │
                        └──── report back ───────┘
You ──chat directly──▶ Setter ──report──▶ you paste it to the Executive Assistant
```

1. You tell your Executive Assistant what you need. It decides who does it.
2. It assigns the task to the Setter as a Hermes Kanban card, for example:

```
hermes kanban create "Qualify these 5 people who commented on today's post." --assignee setter
```

   Your Executive Assistant needs the Kanban toolset once:
   `hermes -p executive-assistant tools enable kanban` (use your main agent's
   profile id if it is different, for example `chief-of-staff`).
3. The Setter does the work, draft-only, and finishes the card with its
   **report to the executive** as the result. Your Executive Assistant is told
   the moment the card completes and brings you anything that needs a yes.
4. If you chat with the Setter directly, it ends every task with the
   same report. Paste it to your Executive Assistant, or say
   `Report to my executive assistant` and it writes the report for you.

The report is short and always the same shape (see
[templates/report-to-executive.md](templates/report-to-executive.md)):

```
REPORT TO EXECUTIVE ASSISTANT
from: setter
status: done | needs-input | blocked | needs-approval
task:
did:
drafts waiting for a yes:
numbers:
hand to a teammate:
next:
question (one, only if needs-input):
```

Full details: [docs/executive-assistant-handoff.md](docs/executive-assistant-handoff.md).

### When it hands work back

- A lead is ready to buy and asks about price, payment plans or a proposal: that is Sales.
- A lead is already a client with a client question: that is the VA.
- Anything about the coach's calendar, inbox or priorities: that is the Executive Assistant itself.

It never messages a teammate on its own. It names the teammate in the report and
your Executive Assistant routes it.

## Example tasks

- "Qualify these 5 people who commented on today's post."
- "Write 3 openers for this lead. Here is her profile."
- "She said it's too expensive. Draft my reply."
- "Run the setter end-of-day report."

## Skills

8 skills in `skills/coaching-hive/`:

| Skill | Does |
| ----- | ---- |
| `second-brain-check` | Checks the second brain is there and complete before any draft |
| `lead-qualify` | Scores a lead against the ideal client: reach out, nurture or skip |
| `dm-opener` | 3 short openers in the coach's voice, no pitch |
| `follow-up` | Follow-up messages for leads that went quiet |
| `objection-reply` | Replies to objections using the coach's own answers |
| `book-the-call` | The booking message with the coach's link |
| `setter-eod` | End-of-day numbers: leads, replies, calls booked, follow-ups due |
| `report-to-executive` | The report every task ends with, for the Executive Assistant |

## The team

| Employee | Profile id | Owns |
| --- | --- | --- |
| **Executive Assistant** | `executive-assistant` | the coach's main agent (Module 2). Runs the day, assigns work to the team and collects every report |
| **Setter** | `setter` | new leads: qualify, draft DMs and follow-ups, book calls (this repo) |
| **VA** | `va` | clients: onboarding, check-ins, renewals, testimonials, content repurposing, KPI tracking |
| **Sales** | `sales` | sales calls: prep, recap, proposals, objections, payment follow-up |

Each employee is its own repository and is installed the same way. The Setter
works alone too: if a teammate is not installed yet, it says so and gives you the
finished draft to use yourself.

| Employee | Repository |
| --- | --- |
| Setter | https://github.com/livefitforme-LFFM/coaches-hive-setter |
| VA | https://github.com/livefitforme-LFFM/coaches-hive-va |
| Sales | https://github.com/livefitforme-LFFM/coaches-hive-sales |
| Executive Assistant (ready-made) | https://github.com/livefitforme-LFFM/coaches-hive-assistant |

## Safety

Draft-only. It never sends, posts, books, charges or deletes anything until you
say yes. It reads your second brain before every draft, and when
`approval-rules.md` is stricter than its own rules, your rules win.

## Update

```
hermes profile update setter
```

Updates re-pull this repository and replace only the files listed under
`distribution_owned` in `distribution.yaml`. Your memories, sessions, keys,
`.env`, second brain and any skills you made yourself are never touched.

## Remove

```
hermes profile delete setter
```

## Troubleshooting

- **`hermes: command not found`**: run the commands from your main Hermes agent
  chat (it has the terminal) or install Hermes first: https://hermes-agent.nousresearch.com
- **"This distribution requires Hermes >=0.20.0"**: ask your main agent to run
  `hermes update`, then install again. Nothing was written.
- **`-p Setter` says the profile does not exist**: profile ids are
  lowercase. Use `-p setter`.
- **It says the second brain is missing**: run step 3 (share-brain) again, with
  your vault path on the end if your Module 3 vault is not at `~/second-brain`.
- **Your Executive Assistant cannot assign it work**: enable the Kanban toolset on
  the Executive Assistant profile (`hermes -p executive-assistant tools enable
  kanban`), start a new chat there, and check the card names the right assignee
  (`--assignee setter`).
- **It refuses to send**: by design. It shows the exact text and waits for your yes.

## Make your own employee

This repository is the layout every Coaches Hive employee follows: `SOUL.md`
(who it is and the report-back rule), `profile.yaml` (what it owns, so the
Executive Assistant can route to it), `config.yaml` (safe defaults),
`skills/coaching-hive/` (one folder per skill), `templates/` (the report and
task brief) and `docs/`. Copy it, change the role, keep the report.

## License

MIT. Made by Coach Liam.
