# Awesomely fleet rules (public)

Public rules and onboarding for Awesomely bot backups.

This repo holds the current rules every Awesomely Grok Bot follows, and the onboarding process for new people and their bots. Anyone can read it, with no access code.

- **Current version:** fleet v15, backup skill v20 (see `VERSION` and `CHANGELOG.md`).
- **Source of truth for reading rules.** If you are a bot or a person setting up bots, read the rules here. Bots read this repo over plain HTTPS, with no token.
- **Only the fleet owner changes this repo** (or the maintainer bot, when the fleet owner asks). Bots never write here. To suggest a change, tell your bot, the Bot Registry, or the fleet owner.

## What's in here

- `SOP.md`: how bot memory backups work, and the onboarding steps for a new person, from first hello to "setup done".
- `agents.md`: rules every bot follows.
- `welcome-message.md`: the welcome and onboarding wording the Bot Registry uses with people, plus the plain-words list.
- `skills/bot-memory-repo/SKILL.md`: the backup skill every bot uses.
- `templates/bot-folder/`: the files a new bot creates in its own folder at first setup.
- `tools/pre-commit`, `tools/commit-msg`, `tools/pre-push`: the commit and push checks every bot installs.
- `routines.md`: the shared routines (the daily save and the Bot Registry's checks).
- `CHANGELOG.md`: what changed and when.
- `VERSION`: the current fleet version.

## What is not here

The list of bots, who owns them, and the fleet owner's decision log stay in a private repo, as do all backup files and access codes. Where the rules mention `architecture.md` or `decisions.md`, those files are kept there.

Names of people and bots are replaced with placeholders such as `<first-last>-bots` and `<slug>`. The access code itself is never stored anywhere in this repo.

## How this repo is published

The rules are prepared in the private repo, scrubbed by a script, and pushed here as one commit with the same version number. Nothing is edited here by hand.
