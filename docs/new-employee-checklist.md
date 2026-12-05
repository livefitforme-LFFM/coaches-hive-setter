# Checklist: add a new Coaches Hive AI employee

Every employee follows the same layout and the same rule: it reports to the
Executive Assistant. Copy `coaches-hive-setter` and work through this list.

## 1. Repository (GitHub, org `livefitforme-LFFM`)

- [ ] Name it `coaches-hive-<id>`. `<id>` is lowercase, letters and hyphens only
      (`setter`, `va`, `sales`, `assistant`; next: `content`, `ads`, ...). It is the
      Hermes profile id, so it must be unique on the coach's machine.
- [ ] `distribution.yaml`: `name: <id>`, `version: 1.0.0`, `hermes_requires: ">=0.20.0"`,
      and `distribution_owned` exactly: `distribution.yaml, profile.yaml, SOUL.md,
      config.yaml, templates, skills/coaching-hive`.
- [ ] `profile.yaml`: `display_name`, and a one-paragraph `description` of what it
      **owns**, ending with "Reports every finished task back to the Executive
      Assistant." This is what the Executive Assistant reads to route work.
- [ ] `SOUL.md`: copy the setter's and change only the role paragraph, the
      "When a task belongs to a teammate" bullets, and `from: <id>` in the report.
      Keep "Read first", "Rules you never break", "Your team" (add the new
      employee to the roster, with the arrow on it) and "Report to the Executive
      Assistant" as they are.
- [ ] `config.yaml`: copy as-is (approvals on memory and skill writes).
- [ ] `skills/coaching-hive/`: one folder per skill, each a `SKILL.md` with
      frontmatter (`name`, `description` in quotes if it contains a colon, `version`,
      `author: Coach Liam`, `license: MIT`), then Steps and Never. Always include
      `second-brain-check` and `report-to-executive` (copy from the setter, change
      `coaches-hive-setter` to the new repo name in `second-brain-check`).
- [ ] `templates/`: copy `report-to-executive.md` (change `from:`) and `task-brief.md`.
- [ ] `docs/`: copy `executive-assistant-handoff.md` and `architecture.md`, change the
      role, the examples and the hand-back bullets.
- [ ] `share-brain.sh`, `LICENSE`, `.gitignore`, `CHANGELOG.md`: copy.
- [ ] `README.md`: copy the setter's. Change the title, role, lesson number,
      install URL, `-p <id>`, examples, skills table, and add the new repo to the
      team tables.

## 2. Add it to the team everywhere

- [ ] Add the new employee to the "Your team" roster in the `SOUL.md` of every
      other employee **and** of `coaches-hive-assistant`, and to the team tables
      in their READMEs. Bump their versions and CHANGELOGs; coaches pick the change
      up with `hermes profile update <id>`.
- [ ] Add a row to the "Who owns what" table in the Executive Assistant's
      `assign-to-employee` skill.

## 3. Test it before Skool

From your own main Hermes agent chat:

```
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-<id> --alias
hermes -p <id> model
curl -fsSL https://raw.githubusercontent.com/livefitforme-LFFM/coaches-hive-<id>/main/share-brain.sh | bash
hermes -p <id> chat
```

- [ ] `Run second-brain-check` says `Second brain OK`.
- [ ] One real task ends with a `REPORT TO EXECUTIVE ASSISTANT` block.
- [ ] From the Executive Assistant: `hermes kanban create "<task>" --assignee <id>`
      runs and the report comes back on the card.

## 4. Skool lesson (Module 4)

Create lesson `4.x Your AI <Role> Employee` with exactly this body, so every
lesson reads the same:

```
AI <Role> Employee: https://github.com/livefitforme-LFFM/coaches-hive-<id>

Description
<the role paragraph from SOUL.md>

This employee reports to your Executive Assistant (Module 2). Every task it
finishes ends with a short report your Executive Assistant acts on.

Steps to install the <Role> AI employee

Go to your main executive Hermes agent chat inside the Hermes desktop app and
paste these one at a time:

Execute this command for me to install this Hermes AI agent:
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-<id> --alias

Execute this command to connect the Hermes <id> AI agent to an AI model:
hermes -p <id> model

Execute this command so the new AI employee can read my second brain:
curl -fsSL https://raw.githubusercontent.com/livefitforme-LFFM/coaches-hive-<id>/main/share-brain.sh | bash

Execute this command to start chatting with the Hermes <id> AI agent:
hermes -p <id> chat

Then, in the new <Role> chat, say: Run second-brain-check.
```

Profile ids are lowercase in every command (`-p va`, never `-p VA`).
