# Changelog

All notable changes to the Coaches Hive Setter distribution.

## 1.5.0 - 2026-12-12

- New teammate: **Social Media** (`social-media`, lesson 4.6, repository
  `coaches-hive-social-media`). Added to the roster in `SOUL.md`, the team tables in
  `README.md` and `docs/chief-of-staff-handoff.md`, and the `hand to a teammate`
  line of the report. The Setter now hands scripts, hooks, captions,
  filming briefs, video edits and social analytics to Social Media.

## 1.4.0 - 2026-12-12

- New teammate: **Developer** (`developer`, lesson 4.5, repository
  `coaches-hive-developer`). Added to the roster in `SOUL.md`, the team tables in
  `README.md` and `docs/chief-of-staff-handoff.md`, and the `hand to a teammate`
  line of the report. The Setter now hands anything that needs building
  or fixing (tools, forms, trackers, automations, integrations, website changes)
  to the Developer.

## 1.3.0 - 2026-12-12

- New teammate: **Marketing** (`marketing`, lesson 4.4, repository
  `coaches-hive-marketing`). Added to the roster in `SOUL.md`, the team tables in
  `README.md` and `docs/chief-of-staff-handoff.md`, and the `hand to a teammate`
  line of the report. The Setter now hands marketing copy, email
  sequences, ads, content plans and funnel analysis to Marketing.

## 1.2.0 - 2026-12-05

- Every employee now reports to the **Chief of Staff** (Module 2, lesson 2.3,
  profile `chief-of-staff`), the agent at the top of the Coaches Hive workforce.
  The Executive Assistant (lesson 2.4) is a teammate that owns the coach's inbox,
  calendar and briefs, and it reports to the Chief of Staff too.
- Renamed: skill `report-to-chief-of-staff` (was `report-to-executive`),
  `templates/report-to-chief-of-staff.md`, `docs/chief-of-staff-handoff.md`.
  The report block is now `REPORT TO CHIEF OF STAFF`.
- `SOUL.md` roster: Chief of Staff (hub), Executive Assistant, Setter, VA, Sales.
  Hand-backs: inbox and calendar go to the Executive Assistant; priorities go to
  the Chief of Staff.
- `profile.yaml` routing description ends "Reports every finished task back to
  the Chief of Staff."
- Kanban setup is now `hermes -p chief-of-staff tools enable kanban`, once.

## 1.1.0 - 2026-12-05

- Install instructions match the Coaches Hive lesson 4.1 Your AI Setter Employee: prompts
  pasted into the main Hermes agent chat in the Hermes desktop app, then share
  the second brain, then `Run second-brain-check`.
- A fixed report block ends every task and completes Kanban cards.
- `second-brain-check` understands the Module 3 vault (reads `index.md` first).
- `share-brain.sh` accepts the vault path as an argument.
- Profile ids documented as lowercase (`setter`). `templates/` added to
  `distribution_owned`.

## 1.0.0 - 2026-11-28

- First release: SOUL, config, 7 skills, share-brain.sh.
