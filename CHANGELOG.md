# Changelog

All notable changes to the Coaches Hive Setter distribution.

## 1.1.0 - 2026-12-05

- Install instructions now match the Coaches Hive lesson 4.1 Your AI Setter Employee: three
  prompts pasted into your main executive Hermes agent chat in the Hermes
  desktop app, then share the second brain, then `Run second-brain-check`.
- Every employee now reports to the **Executive Assistant**. New
  `report-to-executive` skill, `templates/report-to-executive.md`,
  `templates/task-brief.md` and `docs/executive-assistant-handoff.md`.
- `SOUL.md`: the Executive Assistant is the hub of the team roster; a report
  ends every task; Kanban cards complete with the report as the result.
- `profile.yaml` routing description says the employee reports back to the
  Executive Assistant, so Kanban routing and the roster agree.
- `second-brain-check` understands the Module 3 vault (reads `index.md` first)
  and tells the coach the one command to connect it when it is missing.
- `share-brain.sh` accepts the vault path as an argument for vaults that are
  not at the default location.
- Profile ids documented as lowercase (`setter`).
- `templates/` added to `distribution_owned`. Version bumped to 1.1.0.

## 1.0.0 - 2026-11-28

- First release: SOUL, config, 7 skills, share-brain.sh.
