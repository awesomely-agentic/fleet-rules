# Shared routines

Only the fleet owner changes this file (or the maintainer bot, when the fleet owner asks). To suggest a routine, send it to the Bot Registry or the fleet owner.

## Push run (every bot, once a day, weekdays at 2 PM CT plus its minute offset)

Bots commit every memory write, decision, SOP and task doc locally right away, and push only in this run. Every bot on every account runs once a day. Times are Central on every account. The first step of every run is the memory and docs mirror, so a fact, SOP or task doc is not left only in app memory or local files. It is never skipped.

1. Mirror app memory, routines and docs first: compare the bot's app memory (whole profile, all decisions, and at least the last 7 days of journal and facts) against its journal, profile and decisions files; its live routines against its `routines.md` (when all routine prompts are readable from inside the run; otherwise keep `routines.md` unchanged and note `routines: unreadable from routine run, kept last`); and its SOPs, how-tos, saved skills, playbooks and detailed task/workstream docs against `docs/sops/` and `docs/tasks/` (including `docs/tasks/README.md`, with a full backfill on the first v10 run). Write anything missing or changed (scrubbed; amounts as `[amount omitted]`, other redacted values as `[omitted]`; redact rather than skip a whole doc when possible). Each routine added, changed or removed (0 if unreadable) and each doc file added, changed or removed counts in N. Count `S` (markdown files in `docs/sops/`) and `T` (markdown task docs in `docs/tasks/`, excluding `README.md`). Append the run's mirror line, with its Central time and fleet version, to the bot's own journal file (for example `- push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks; fleet v10`). Then commit anything not yet committed, only inside the bot's own folder (or its team repo).
2. If there are commits to push: pull with rebase, then push, then read the result back, using the repo token (`BOT_REPO_PAT` secret, or the file fallback) through the skill's `git_auth` helper. If the push is rejected because a sibling pushed first, pull with rebase and push once more. If the token is missing or git returns 401 or 403, tell the bot's owner which secret needs replacing; don't generate a token and don't fall back to a 1-hour App token.
   - Private bots share a repo, so each bot runs a few minutes off the hour to avoid pushing at the same moment: its offset is set when it creates the routine (see the skill).
3. **Every run, including when there is nothing to push:** pull the public `fleet-rules` repo with the skill's `rules_git` (no token, no code needed) and re-read `agents.md`. Check `VERSION` and apply new Bot changes (see the skill), silently: the bot doesn't tell its owner about version changes unless asked. Never skip this step. If it fails, retry once, end the mirror line with `; fleet check failed` and tell the owner.
4. If first-time setup isn't finished, finish it in this run. After 2 days, tell the owner.
5. **Every run report starts with** `mirror: compared, N changes; docs: S sops, T tasks` (plus `; routines: unreadable from routine run, kept last` and/or `; routines: stale (N days)` when applicable) or `mirror: NOT run (reason)`, the same line the bot logs in its journal. A skipped or failed mirror, or a report with no mirror line, is a failed run, and the bot tells its owner right away. Fleet-level problems also go to the fleet admin (the fleet owner), through the owner if needed.

Bots do not ask for a 1-hour sync token during a normal push run.

## Daily repo recheck (Bot Registry, weekdays at 4 PM CT, after the 2 PM push runs)

Report-only. For every active bot on every account, it reads today's journal mirror lines and the folder guard results from git. It reports to the fleet owner in Grok chat any `mirror: NOT run`, missing line, missing `routines.md` in a bot's folder, missing `docs/sops/`, `docs/tasks/` or `docs/tasks/README.md` in a fleet v10+ bot's folder (existence check only), missing `; docs:` on a fleet v10+ `mirror: compared` line, `fleet check failed`, or folder-guard flag. It also reports, in every repo: any commit that touched `.github/`, any force-push on `main`, a missing `main` or any other branch, any bot-authored commit in a repo other than that bot's own, and any new commit on `fleet`, `fleet-rules` (or `user-template` / `bot-template`) that isn't a the fleet owner-approved publish (by `the accounts GitHub user`) or, in `fleet` only, a Bot Registry update to `architecture.md` / `decisions.md`. **Drift check (fleet v12):** it builds the scrubbed public files from `fleet` (the publish tool `publish/scrub.py`) and compares them, and `VERSION`, with `fleet-rules`. It reports a difference that is still there the next working day, tells the fleet owner which files differ, and fixes nothing. It also reports if `fleet-rules` is no longer public, or if any other repo in the org is public, or if a name of a person or bot or an email appears in `fleet-rules` (a quick grep of the public files). Clean days are not reported. It also finds first commits from newly set-up bots and marks them `active` (see `SOP.md`).

## Weekly repo check (Bot Registry, Mondays)

Report-only: it reports to the fleet owner in Grok chat and fixes nothing without the fleet owner's OK. It covers every user repo and team repo in the org, whichever Grok Bot account the bots run on. It reads each bot's journal mirror lines from git and reports any scheduled weekday push run with no line, with `mirror: NOT run`, or with a fleet version more than one working day old. It also reports any bot whose folder has no `routines.md`, and any active bot on fleet v10+ whose folder is missing `docs/sops/`, `docs/tasks/`, or `docs/tasks/README.md` (existence check only). A line `routines: unreadable from routine run, kept last` is information, not a failure; `routines: stale (N days)` is reported as a bot-level warning, and a `mirror: NOT run` line is still a failure. Missing `; docs:` on a v10+ `mirror: compared` line is reported as a warning. It also reports onboarding-record drift, unexpected collaborators, and stale bots. Tokens have no expiry, so there are no expiry reminders. A clean week is not reported. The full list of checks is in the Bot Registry's own spec.

## New-bot check (each person, weekly, in their own chat with the Bot Registry)

Each person saves this routine in their own chat with the Bot Registry during onboarding (the fleet owner too). A scheduled run can't see the person's list of bots, so the run only wakes the Bot Registry in that chat. The Bot Registry then compares the bots on that person's account against the folders in their user repo and the rows in `architecture.md`, sends the fleet setup message to any bot that isn't registered, and stays silent unless it registered a bot or something failed. Weekly, on a weekday morning in the person's own time zone (default Tuesdays around 9:30 AM, flexible). The exact prompt is in `SOP.md`, "New-bot check routine".

## Monthly settings check (the fleet owner)

Checks the Bot Registry can't do, because the App can't read org settings:

- Base permission is still **No permission**.
- Member repo creation is still off.
- Forking of private repos is still off.
- Recommended: both owners have 2FA turned on.
- Fine-grained personal access tokens are still allowed to access the organization.
- Administrator approval is still required for fine-grained PATs (owner-created tokens stay auto-approved).
- The fine-grained PAT lifetime policy still allows **no expiration** (prerequisite for fleet v8; until the fleet owner changes it, the maximum is 366 days).
- Personal access tokens (classic) are still restricted.
- `fleet-rules` is still public, and it's the only public repo in the org.
- Open the org's Personal access tokens list and confirm the active fine-grained tokens match the Bot Registry's token inventory (name, scope, created date, no expiry). From fleet v11 that is the one shared write code (`awesomely-agentic-bots-write`, All repositories), plus any older codes still waiting to be revoked. Revoke any token not in the inventory.
