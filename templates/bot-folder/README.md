# SLUG

- **Bot:** BOT NAME
- **Owner:** FIRST LAST
- **bot_type:** private
- **Purpose:** ONE LINE

This folder is a private, one-way mirror of this bot's memory. The bot writes to it; nobody edits it by hand.

Shared rules live in [awesomely-agentic/fleet-rules](https://github.com/awesomely-agentic/fleet-rules). Start with `agents.md` there.

## Layout

- `memory/profile.md`: a short, current summary of the bot
- `memory/journal/YYYY-MM.md`: one file per month, append-only
- `decisions/decisions.md`: all decisions, append-only, using the template in that file
- `routines.md`: this bot's routines (name, schedule, on or paused, and the saved prompt, scrubbed)
- `docs/sops/`: this bot's SOPs, how-tos, saved skills and playbooks, as markdown (scrubbed)
- `docs/tasks/`: detailed documentation for tasks and workstreams (`TD-###-short-name.md` or `<short-name>.md`, plus `README.md` index, scrubbed)
- `skills/`: not used for backups (kept so older folders stay the same; this bot's own saved skills are backed up in `docs/sops/`)
- `CHANGELOG.md`: notable changes to this bot
