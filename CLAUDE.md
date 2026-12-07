@AGENTS.md

# Claude-specific notes

- Project rules, workflow, scripts and file layout live in `AGENTS.md`; keep
  them there and do not duplicate them in this file.
- Skills are in `.claude/skills/` and are invoked as `/tax-prep`,
  `/tax-cheatsheet`, `/tax-interview`, `/tax-return`, `/tax-audit` and
  `/tax-advisor`.
- Use the AskUserQuestion tool for enumerable interview choices.
