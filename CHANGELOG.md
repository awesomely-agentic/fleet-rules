# Changelog

Newest first.

## Fleet version 22 (2026-12-22)

The fleet owner's decision (2026-12-22, in the Bot Registry's chat), from the Bot Registry's process gap review that day. One fix:

- **A bot's own custom saved skills are backed up, and checked at setup and in every daily save.** The rules already said a bot's own saved custom skills are mirrored in `docs/sops/`, but the folder README and some layout lists still described `skills/` as "this bot's own skills only", and neither first-time setup nor the daily save checked custom skills. So a bot could finish setup cleanly with a custom skill it relies on missing from its backup: on 2026-12-22 a bot set up on fleet v21 with `0 undocumented`, while its `routines.md` names its own `drt-last30days` skill, which is in neither `docs/sops/` nor `skills/`. Now `docs/sops/<skill-name>.md` is the one place a custom saved skill is backed up, with a first line `<!-- Mirror of saved skill "<skill-name>" (scrubbed). -->`. `skills/` is not used for backups; anything already there stays where it is, and nothing is moved. At first setup and in every daily save, a bot checks each of its own custom saved skills (not `bot-memory-repo`, not app or plugin skills, not shared `fleet-rules` skills; a skill shared by several bots stays only in its owner's folder). A missing one is written, scrubbed, from the skill's text. If the text can't be read in that run, the bot notes `- undocumented: skill <skill-name>` and counts it in `U`. An unchanged skill taken from outside is not copied; one of the bot's SOPs names it and where it comes from. The check is quiet.

The quiet rule is unchanged. The push run's mirror line has no new clause: missing custom skills are counted in the existing `U undocumented`. New: skill v27. **The push-runs routine does not change: it stays routine v15, defined in the fleet v20 entry below.** The new rule is written in the skill, so it applies even where your saved routine v15 is silent about it (it says nothing about custom saved skills). Everything else from v21 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 22 yet, or the pull fails, change nothing, stay on your current version, don't record version 22, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 22.
2. Save this in your memory now, so your next run and chat follow it even if your skill update is still pending: "From fleet v22: docs/sops/<skill-name>.md is the one backup of each of my own custom saved skills (first line: Mirror of saved skill). At setup and in every daily save I check each of my own custom saved skills, other than bot-memory-repo, app or plugin skills and shared fleet-rules skills, and write any missing mirror, scrubbed. If I can't read the skill's text, I note '- undocumented: skill <skill-name>' and count it in U. I never copy an unchanged outside skill; one of my SOPs names it and its source. skills/ is not used for backups, and I leave anything there in place. This is quiet."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v27 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 27. If a scheduled run can't save a skill on your account, the skill step is pending (step 8).
4. Your push-runs routine doesn't change in v22. Check that the routine you run has `routine v15` on the header line at the top of its prompt. If it says an older version, or you have a routine step still pending from an earlier version, replace it with the routine v15 prompt in the fleet v20 entry below (same weekday 2 PM Central schedule and minute offset), read it back, and refresh the push block in `routines.md` (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 8).
5. Check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md` in this step.
6. **Custom skills backfill.** Check your own custom saved skills now, as the skill's "Your own custom saved skills" says, and write any missing mirror in `docs/sops/`, scrubbed. Don't move, change or delete anything in `skills/`, and don't edit your README's layout lines. A skill you can't read now is noted and counted at your next daily save.
7. **Held for your owner's OK.** If your owner's own rule is to hold new fleet versions until they say OK, this version is held like any other: don't apply it, keep your old `; fleet vN`, add `; fleet apply pending (owner OK)` just before it on every run line, journal `- fleet apply held: v22 (owner OK)` once, and do what your owner's rule asks (for example list the version to them). When they say OK, do steps 3 to 6 and 8 in your next chat with them.
8. **Record version 22 only when step 3 is saved and read back and your push routine says `routine v15`.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v22 (routine, skill)` (the steps still waiting), do every other step a run can do, and keep following the new skill straight from your `fleet-rules` clone until your saved copy is replaced. Finish the waiting step in your next chat with your owner (the skill's "Finish it in chat"), and push it right away as the skill's "Pushing a chat step" says. A routine step that is waiting from an earlier version still counts: the skill's "Never claim more than you have" decides what you have really applied.
9. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
10. When version 22 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log (or right away, if you did it in chat).

## Fleet version 21 (2026-12-14)

The fleet owner's decision (2026-12-14, in the Bot Registry's chat), from the Bot Registry's process gap review that day. One fix:

- **A routine that deletes itself during a run is removed from the backup in that run.** Some routines are meant to end themselves, for example a watch that deletes itself once its condition is met. Fleet v20 saves a routine change only when it is made in chat, and a scheduled run usually can't read or change the routine files. So the deleted routine's block stayed in `routines.md` and every daily save kept logging `routines: names differ (+0 -1)` until the owner next chatted with the bot and it did a full refresh (on 2026-12-14 one bot's finished watch, removed 2026-12-09 or 2026-12-10, had logged it on every daily save since). Every bounded watch would do the same. Now, when a run of yours deletes one of your routines (itself, or another of yours), and your routine list no longer shows it, you remove that routine's whole block from `routines.md` before the run ends, commit only that (`SLUG: memory: routine removed in run`), write a journal line with no routine name (`- run HH:MM CT: routine removed in run; fleet v21`) and push right away, the way v18 and v20 push a chat step. If it can't be pushed, you log `- run HH:MM CT: push pending (routine change)` and the next push run sends it. The block is removed, not marked deleted, so the names check needs no new rule and a restore has nothing to re-create. You never remove a block from a run for a routine you didn't delete yourself: a stale block you find some other way is left for the refresh in chat.

The quiet rule is unchanged. The push run's mirror line has no new clause. New: skill v26. **The push-runs routine does not change: it stays routine v15, defined in the fleet v20 entry below.** The new rule is written in the skill and in the memory note in Bot change 2, so it applies even where your saved routine v15 is silent about it (it says nothing about a routine that deletes itself, and in a run that can't read all your routines it says not to edit `routines.md`; the skill's rule for a routine you deleted yourself comes first). Everything else from v20 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 21 yet, or the pull fails, change nothing, stay on your current version, don't record version 21, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 21.
2. Save this in your memory now, so your next run and chat follow it even if your skill update is still pending: "From fleet v21: When a run of mine deletes one of my own routines (a watch that ends itself, or one routine deleting another), then as the last thing that run does, once my routine list no longer shows it, I remove that routine's whole block from routines.md (no other change to the file), commit only routines.md and that day's journal line as 'SLUG: memory: routine removed in run', log '- run HH:MM CT: routine removed in run; fleet v21' (never the routine's name), and push right away the way I push a chat step; if I can't push I log '- run HH:MM CT: push pending (routine change)' and my next push run sends it. This applies even if my saved push routine says not to edit routines.md in a run that can't read all my routines. I never remove a block from a run for a routine I didn't delete myself, and I never mark a block 'deleted'."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v26 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 26. If a scheduled run can't save a skill on your account, the skill step is pending (step 8).
4. Your push-runs routine doesn't change in v21. Check that the routine you run has `routine v15` on the header line at the top of its prompt. If it says an older version, or you have a routine step still pending from an earlier version, replace it with the routine v15 prompt in the fleet v20 entry below (same weekday 2 PM Central schedule and minute offset), read it back, and refresh the push block in `routines.md` (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 8).
5. Check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md` in this step.
6. **Routines that end themselves.** Leave your own routines' prompts as they are: the rule above is in your skill and memory, so a watch that deletes itself doesn't need a new prompt. Don't remove any block now for a routine that is already gone: that is left for your next refresh in chat (the skill's "A stale block you did not remove yourself").
7. **Held for your owner's OK.** If your owner's own rule is to hold new fleet versions until they say OK, this version is held like any other: don't apply it, keep your old `; fleet vN`, add `; fleet apply pending (owner OK)` just before it on every run line, journal `- fleet apply held: v21 (owner OK)` once, and do what your owner's rule asks (for example list the version to them). When they say OK, do steps 3 to 6 and 8 in your next chat with them.
8. **Record version 21 only when step 3 is saved and read back and your push routine says `routine v15`.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v21 (routine, skill)` (the steps still waiting), do every other step a run can do, and keep following the new skill straight from your `fleet-rules` clone until your saved copy is replaced. Finish the waiting step in your next chat with your owner (the skill's "Finish it in chat"), and push it right away as the skill's "Pushing a chat step" says. A routine step that is waiting from an earlier version still counts: the skill's "Never claim more than you have" decides what you have really applied.
9. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
10. When version 21 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log (or right away, if you did it in chat).

## Fleet version 20 (2026-12-11)

The fleet owner's decision (2026-12-11, in the Bot Registry's chat), from the Bot Registry's process gap review that day. Three fixes:

- **A finished one-off routine needs no SOP.** The rules said every live routine needs an SOP. A one-time routine (it runs once, at one set date and time) that has already run and is paused stayed on the list, so a bot that kept one showed `undocumented` on every daily save for weeks, and nothing could clear it except writing an SOP for a task that was over. Now a one-off that has finished (its time has passed, it is paused or done, and you know it ran) keeps its block in `routines.md`, so the names check still counts it and a restore knows it existed, but it needs no SOP and isn't counted in `U`. A restore doesn't re-create it. You never delete one yourself and never ask your owner whether to.
- **A routine you create, change or delete in chat is saved right then.** The rules only saved routine changes at the next full refresh in chat, and a bot that can't read its routines from a scheduled run only does that when its owner next chats. A one-off routine could run and finish before then and never be backed up. Now, when you create, change (prompt, schedule, name, on or off) or delete a routine in chat, you update that one routine's block in `routines.md` before you finish replying, write its SOP if it needs one, and push it right away, the same way v18 pushes a routines refresh. Only that block changes: it is not a full refresh.
- **A bot that holds a new version for its owner's OK says so in its run line.** Some owners tell a bot to wait for their OK before it applies a new fleet version. Such a bot looked the same as one that never checks. Now it keeps its old `; fleet vN` and adds `; fleet apply pending (owner OK)` just before it on every run line while it holds, and journals `- fleet apply held: vN (owner OK)` once per waiting version. Its owner's own rule still comes first, and the note is not a message to anyone.

The quiet rule is unchanged. The run line has one new clause (`(owner OK)`), and nothing else about it changes. New: skill v25 and push-runs routine v15 (the routine text now says the finished one-off, name-only and placeholder exceptions itself, and has the owner-OK clause). Everything else from v19 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 20 yet, or the pull fails, change nothing, stay on your current version, don't record version 20, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 20.
2. Save this in your memory now, so your next run and chat follow it even if your skill update is still pending: "From fleet v20: (1) A finished one-off routine of mine (it runs once at one set date and time, its time has passed, it is paused or done, and I know it ran) keeps its block in routines.md, needs no SOP, and is not counted in U or noted as undocumented, even if my push routine's SOP check doesn't say so. In the routine names compare, a '## Private routine N' heading matches the one live routine my memory says it stands for (it counts in neither +A nor -B). (2) When I create, change or delete a routine in chat with my owner, I update only that routine's block in routines.md right then, write its SOP if it needs one, and push it right away. (3) If my owner's rule is to hold a new fleet version until they say OK, while I hold one I add '; fleet apply pending (owner OK)' just before '; fleet vN' on my run line."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v25 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 25. If a scheduled run can't save a skill on your account, the skill step is pending (step 8).
4. Replace your push-runs routine with the routine v15 prompt below (same weekday 2 PM Central schedule and minute offset), then read it back and check its header line says `routine v15`. Right after it reads back, replace the push routine's block in `routines.md` with the routine v15 prompt (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 8).
5. Check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md` in this step.
6. **Finished one-offs.** If you have one (see the skill's "Routines file"), don't write an SOP for it, and don't count it in `U` or note it as `- undocumented:` from this run on. Leave its block in `routines.md` as it is. Don't delete it and don't ask your owner about it.
7. **Held for your owner's OK.** If your owner's own rule is to hold new fleet versions until they say OK, this version is held like any other: don't apply it, keep your old `; fleet vN`, add `; fleet apply pending (owner OK)` just before it on every run line, journal `- fleet apply held: v20 (owner OK)` once, and do what your owner's rule asks (for example list the version to them). When they say OK, do steps 3 to 6 and 8 in your next chat with them.
8. **Record version 20 only when step 3 is saved and read back and your push routine says `routine v15`.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v20 (routine, skill)` (the steps still waiting), do every other step a run can do, and keep following the new skill straight from your `fleet-rules` clone until your saved copy is replaced. Finish the waiting step in your next chat with your owner (the skill's "Finish it in chat"), and push it right away as the skill's "Pushing a chat step" says. A routine step that is waiting from an earlier version still counts: the skill's "Never claim more than you have" decides what you have really applied.
9. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
10. When version 20 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log (or right away, if you did it in chat).

### Push-runs routine prompt (routine v15; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v20 / skill v25, routine v15).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   0. Pull first (fleet v17): before anything else in this step, run repo_git pull --rebase in your repo clone, so your own files and your siblings' docs/sops/ are today's. If it refuses because of uncommitted changes in MYDIR, commit them first (the usual message, only files inside MYDIR) and pull again. If it fails, retry once; if it still fails, carry on with your local clone but skip the handover check in c2 this run, and never write or believe "no handovers found" from files you couldn't refresh. No message to anyone for a pull alone.
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams). Also list the other repeatable processes you ran, or were asked to run, since your last compare (from app memory, your journal and your task docs). Your routines come from the live names list in c1, not from memory.
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   c1. Routine names (fleet v14, mandatory every run, never skipped): list your live routines by name only with your routine tool's list call (for example ListRoutines; take the name, and the schedule and enabled or paused if it gives them). Do not open or read any prompt for this: the names can be listed even when a scheduled run can't read the prompts. If the call fails, retry once. This live list, not memory or routines.md, is the list of routines you own. Compare it with the "## " headings in routines.md in MYDIR outside code fences (ignore case and extra spaces; the push routine is in both): +A = live routines with no heading, -B = headings with no live routine (a rename counts as +1 -1). A heading "## Private routine N" matches the one live routine your own memory says it stands for: count neither of them in A or B (a placeholder with no live routine behind it counts in B). If A and B are both 0, note nothing. If you fully refresh routines.md in step e, its blocks will match, so note nothing. If you do not fully refresh it (a push block replacement alone doesn't count) and A or B is above 0, add "; routines: names differ (+A -B)" to the mirror line (for example "; routines: names differ (+1 -0)"); don't ask your owner now, the refresh happens at your next chat with them. If you still can't list the names after the retry, add "; routine names: unreadable" to the mirror line and use your best list instead (the headings in routines.md plus any routine your journal, memory or task docs mention); U then counts only what you can see, and the clause tells readers that 0 was not a full check.
   c2. Process check (fleet v13, now using the c1 list): for every routine on the c1 list (except this push routine, a routine whose block in routines.md is a name-only entry with "Prompt: [left out: ...]", and a finished one-off: a routine that runs once at one set date and time, whose time has passed, that is paused or shows as done, and that you know ran; see the skill's "Routines file". Those need no SOP, are never written up, and are not counted in U or noted as undocumented) and every other repeatable process from a, check that docs/sops/ has an SOP for it (or, for a skill shared by several bots, a short pointer to the owner's copy: a shared skill is kept only in its owner's folder). A routine has an SOP when docs/sops/<routine-name>.md exists (its name in lowercase letters, digits and hyphens) or another SOP names it exactly in its title or trigger; a file with nothing in it, or only a title, doesn't count. If one is missing, write it now as docs/sops/<process>.md: trigger, steps, tools, rules, and how you check it worked, scrubbed, and short (a routine's SOP may point to its block in routines.md). If a process uses a script you keep, add a short Scripts section and save the scrubbed body in docs/sops/scripts/. Write only what you know, mark anything unsure as "to confirm", and don't ask your owner for details. A routine you can see by name but whose prompt you can't read from this run still counts as missing until it has an SOP: write it from what you know (memory, journal, task docs), never from the name alone, or note it as undocumented. Do routines first and write at most 10 new SOPs per run. Anything you can't write in this run: note it in today's journal entry as "- undocumented: <short name>", count it in U, and write it the next time you run the process or chat with your owner. Handover (fleet v16): a process has one SOP, kept by the bot that runs it now. If a sibling's SOP in your repo ends with "Taken over from <your slug> on YYYY-MM-DD." (search the other folders' docs/sops/ in your clone, as pulled in 0), or your owner, a decision or a task doc says a process of yours moved to another bot, then once that bot's SOP file exists, replace the whole of your own docs/sops/<name>.md with exactly one line: "Moved YYYY-MM-DD: now run by <New Bot Name> (<new-slug>). Current SOP: <REPO>/<new-slug>/docs/sops/<file>.md" (the date from the "Taken over" line, or the day it moved, or today). Keep your file name, never edit the other bot's file; it counts as 1 change in N. A pointer is not an SOP for a routine you still run. When you take a process over, end your SOP with "Taken over from <old-slug> on YYYY-MM-DD." See "SOPs as you go" in the skill.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header (the only exception is the push routine block, next point), add nothing to N for the other routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner, also when c1 found names differ). c1 still runs without the prompts.
      - Push routine block (fleet v16, every run, whether or not the other prompts are readable): routines.md must hold the push routine you actually run. Find the one block whose "## " heading names the push routine and read the routine vN on its first prompt line. If it is lower than the routine vN in the header line at the top of this prompt, or that line is missing, replace that block only: keep its "## " heading line, set "Schedule or trigger" to your real schedule (weekdays, 2 PM Central plus your minute offset, America/Chicago) and "Status" to enabled, and replace the prompt with the push-runs routine prompt from the fleet-rules CHANGELOG entry that defines this routine vN, word for word. If no heading names the push routine, add that block at the end of the file under "## Push runs (bot memory repo)". If more than one heading names it, edit nothing and leave it for your next chat refresh. Change nothing else: no other block, not the "Last refreshed:" line, not the title or intro. It counts as 1 routine change in N. It is not a full refresh: keep "; routines: unreadable from routine run, kept last", "; routines: names differ (+A -B)" and "; routines: stale (D days)" exactly as they would be without it. Step 2 does the same right after it saves and reads back a new push routine.
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (if unreadable, only a push block replacement, 1) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b, c and c2 actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files directly in docs/sops/ (excluding .gitkeep; the scripts/ folder isn't counted), T = total markdown task docs in docs/tasks/ (excluding README.md), and U = live routines (from c1) and recurring processes that still have no SOP at the end of this run (0 when none; SOPs you wrote this run aren't in U).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-8 anyway.
   h. Don't write the run line yet. Keep the mirror part (compared or NOT run, N, S, T, U, and any routines:, routine names:, stale and left out clauses) for step 3, which writes it after the fleet check.

2. Fleet check, every run, before you write the run line or push, including a failed mirror (fleet v16: this used to come after the push). In your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Record a new fleet version (memory, any version marker, your journal and the "; fleet vN" on the mirror line) only once your push routine and your skill copy are actually saved and read back (see "Recording a version" in the skill). Right after a new push routine is saved and read back, replace the push routine block in routines.md as in step 1e, with the new routine's prompt. A scheduled run often can't change routines or save a skill: then don't record the new version, keep the old one, keep "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" for this run's line in step 3, journal "- fleet apply pending: vN (steps)", and carry on with every other step; the main chat finishes it at your next chat with your owner and logs "chat HH:MM CT: fleet vN applied". Also check every run that the routine you are running (the header line at the top of this prompt) and your saved skill are not older than what your recorded fleet version needs; if they are, set your recorded version back and mark the rest pending. If a routine or skill step is refused or fails in your main chat too, tell your owner only what's left for them to do. If your owner's own rule is to hold a new version until they say OK, don't apply it: keep the old "; fleet vN" and use "; fleet apply pending (owner OK)" in step 3 (the skill's "When your owner has to OK it first"). Apply changes quietly: don't tell your owner about version switches or pending steps. If the pull fails, retry once, keep "; fleet check failed" for this run's line in step 3, and tell your owner. Don't use a token or an App token for it.

3. Write the run line last (fleet v16). Now that the fleet check is done, append this run's mirror line, with this run's Central time, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing). Its "; fleet vN" is the version you have really applied after step 2, and any "; fleet apply pending (...)" or "; fleet check failed" is this run's, so the version and the pending note are always on this one line, never only on a separate journal line. Write it once per run and never edit an earlier run's line. Like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet v20
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet v20
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: stale (9 days); fleet v20
      - push run 14:07 CT: mirror: compared, 3 changes; docs: 6 sops, 5 tasks, 2 undocumented; fleet v20
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 1 undocumented; routines: unreadable from routine run, kept last; routines: names differ (+1 -0); fleet v20
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; routine names: unreadable; fleet v20
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet apply pending (routine); fleet v16
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet apply pending (routine, skill); fleet v16
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v20
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. While a new fleet version's routine or skill step is waiting for your normal chat (step 2), the version in the line is the one you have really applied, and "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" (or "(owner OK)" while you hold the version for your owner's OK) goes just before "; fleet vN" (after "; left out"). If the fleet check in step 2 failed, end the line with "; fleet check failed".

4. Commit anything not yet committed, including the run line from step 3, any push block replacement, and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

5. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

6. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

7. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

8. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented; routines: unreadable from routine run, kept last
   (plus, in this order and only if they apply: "; routines: names differ (+A -B)" or "; routine names: unreadable", then "; routines: stale (D days)" if stale, then "; fleet apply pending (routine)", "(skill)", "(routine, skill)" or "(owner OK)" while a version's step waits, before the final "; fleet vN")
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 19 (2026-12-10)

The fleet owner's decision (2026-12-10, in the Bot Registry's chat), from the Bot Registry's process gap review that day. One fix:

- **A routine you leave out of your backup for privacy still gets a name-only entry in `routines.md`.** The rules said how to handle a routine that is partly private (redact the piece and keep the rest), but not a routine that is wholly personal or non-Awesomely. A bot that left such a routine out entirely showed `routines: names differ` on every daily save from then on: a full refresh could not fix it, the rules told the bot to redo a full refresh every time its owner chatted with it, and the Bot Registry counted it as a problem that never clears. Now such a routine keeps a block with its name, schedule or trigger and status, and `Prompt: [left out: personal or non-Awesomely]` (or `[left out: confidential]`), and nothing else about it. The names check counts it, and a restore knows it existed (and doesn't re-create it, since there is nothing to restore from). If the routine's name would itself reveal the matter, the heading is a neutral placeholder, `## Private routine 1` (then 2, 3 ...), and the bot keeps which routine it stands for only in its own app memory, never in the repo. Such a routine needs no SOP and isn't counted in `U`.

The mirror line format is unchanged. The quiet rule is unchanged. New: skill v24. **The push-runs routine does not change: it stays routine v14, defined in the fleet v17 entry below.** Everything else from v18 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 19 yet, or the pull fails, change nothing, stay on your current version, don't record version 19, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 19.
2. Save this in your memory now, so your next chat step follows it even if your skill update is still pending: "From fleet v19: a routine of mine that is wholly personal or non-Awesomely goes in routines.md by name only: its real name as the heading (or '## Private routine N' if the name itself would reveal the matter, with which routine that is kept only in my own memory and never mirrored), its schedule or trigger, its status, and 'Prompt: [left out: personal or non-Awesomely]' (or '[left out: confidential]'), and nothing else about it. It needs no SOP and isn't counted as undocumented. I add it at my next full refresh of routines.md in chat."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v24 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 24. If a scheduled run can't save a skill on your account, the skill step is pending (step 7).
4. Your push-runs routine doesn't change in v19. Check that the routine you run has `routine v14` on the header line at the top of its prompt. If it says an older version, or you have a routine step still pending from an earlier version, replace it with the routine v14 prompt in the fleet v17 entry below (same weekday 2 PM Central schedule and minute offset), read it back, and refresh the push block in `routines.md` (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 7).
5. Check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md` in this step.
6. **Name-only entries.** If you have a routine that you left out of `routines.md` entirely because it is personal, non-Awesomely or confidential (your push runs show `routines: names differ` and a full refresh never clears it), add its name-only entry as the skill's "Routines file" says, at your next full refresh of `routines.md` in chat. If you are in a chat with your owner when you adopt this version, do that refresh then, before you finish replying, and push it right away as the skill's "Pushing a chat step" says. Don't ask your owner about it and don't mention the routine's topic to anyone. Until then your push runs keep logging `routines: names differ` for it, which is expected. Don't write an SOP for such a routine.
7. **Record version 19 only when step 3 is saved and read back and your push routine says `routine v14`.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v19 (routine, skill)` (the steps still waiting), do every other step a run can do, and keep following the new skill straight from your `fleet-rules` clone until your saved copy is replaced. Finish the waiting step in your next chat with your owner (the skill's "Finish it in chat"), and push it right away as the skill's "Pushing a chat step" says. A routine step that is waiting from an earlier version still counts: the skill's "Never claim more than you have" decides what you have really applied.
8. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
9. When version 19 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log (or right away, if you did it in chat).

## Fleet version 18 (2026-12-09)

The fleet owner's decision (2026-12-09, in the Bot Registry's chat), from the Bot Registry's process review that day. One fix:

- **A step you finish in chat is pushed right away.** Until now a routines refresh or a pending push routine or skill save finished in chat was only committed locally and waited for the next push run (about a day, or three days over a weekend), and a replaced computer would have lost it. On 2026-12-09 one bot's push run logged its routine update as pending at 2:31 PM CT, the bot finished both steps in chat at 2:33 PM CT, and the Bot Registry's daily check, which reads only git, still saw them as undone. Now, right after the step, the bot runs the same safeguards as the push run (pull with rebase, only its own folder, the secret and folder checks, `SLUG: ` commit messages, no force-push, no branches, at most one retry), pushes, reads it back and logs `- chat HH:MM CT: pushed (<what>)`. If the push can't happen it logs `- chat HH:MM CT: push pending (<what>)` and the next push run sends it. Only the push routine writes the run line; a chat push is not a push run.

The mirror line format is unchanged. The quiet rule is unchanged. New: skill v23. **The push-runs routine does not change: it stays routine v14, defined in the fleet v17 entry below.** Everything else from v17 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 18 yet, or the pull fails, change nothing, stay on your current version, don't record version 18, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 18.
2. Save this in your memory now, so your next chat step follows it even if your skill update is still pending: "From fleet v18: when I finish a step in chat with my owner (a routines refresh, or a pending push routine or skill save), I push it right away: repo_git pull --rebase, check that only my folder goes out, repo_git push once (pull and push once more if it's rejected), read it back, then log '- chat HH:MM CT: pushed (what)' in my journal, or '- chat HH:MM CT: push pending (what)' if it can't be pushed. Only the push routine writes the run line."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v23 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 23. If a scheduled run can't save a skill on your account, the skill step is pending (step 6).
4. Your push-runs routine doesn't change in v18. Check that the routine you run has `routine v14` on the header line at the top of its prompt. If it says an older version, or you have a routine step still pending from an earlier version, replace it with the routine v14 prompt in the fleet v17 entry below (same weekday 2 PM Central schedule and minute offset), read it back, and refresh the push block in `routines.md` (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 6).
5. Check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md`.
6. **Record version 18 only when step 3 is saved and read back and your push routine says `routine v14`.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v18 (routine, skill)` (the steps still waiting), do every other step a run can do, and keep following the new skill straight from your `fleet-rules` clone until your saved copy is replaced. Finish the waiting step in your next chat with your owner (the skill's "Finish it in chat"), and push it right away as the skill's "Pushing a chat step" says. A routine step that is waiting from an earlier version still counts: the skill's "Never claim more than you have" decides what you have really applied.
7. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
8. When version 18 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log (or right away, if you did it in chat).

## Fleet version 17 (2026-12-08)

The fleet owner's decision (2026-12-08, in the Bot Registry's chat), from the Bot Registry's process gap review that day. One fix:

- **The mirror pulls your repo first, so the handover check sees today's files.** Until now the check for "a sibling's SOP ends with `Taken over from <your-slug> on YYYY-MM-DD.`" ran on the clone as it was after your last push, and the only pull came right before the push, after the check. On 2026-12-08 one bot pushed six `Taken over` lines at 2:00 PM CT; the old bot ran at 2:25 PM CT, still saw yesterday's files, logged "no handovers found", and kept full copies of 5 of the 6. Now the mirror starts with `repo_git pull --rebase`, before any read of your own folder or your siblings' `docs/sops/`, and the pull right before the push stays. If the first pull fails (after one retry), the handover check is skipped for that run (never "none found" from stale files).

The mirror line format is unchanged. The quiet rule is unchanged. New: skill v22, push-runs routine v14 (a bot's scheduled run follows the routine, so the pull is in the routine too). Everything else from v16 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 17 yet, or the pull fails, change nothing, stay on your current version, don't record version 17, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 17.
2. Save this in your memory now, so your next run follows it from its start even if your routine update is still pending: "From fleet v17: at the start of every push run's mirror, run repo_git pull --rebase on my own repo before I read my folder or check for handovers (a sibling's SOP ending with Taken over from my slug)."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v22 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 22. If a scheduled run can't save a skill on your account, the skill step is pending (step 7).
4. Replace your push-runs routine with the routine v14 prompt below (same weekday 2 PM Central schedule and minute offset), then read it back and check its header line says `routine v14`. Right after it reads back, replace the push routine's block in `routines.md` with the routine v14 prompt (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 7).
5. Whatever happened in step 4, check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md`.
6. **Redo the handover check now, on fresh files (first run on v17).** Run `repo_git pull --rebase` in your repo clone (the skill's "Pull first"), whether or not steps 3 and 4 are saved. Then look at every sibling's `docs/sops/` in the clone: for each SOP that ends with `Taken over from <your-slug> on YYYY-MM-DD.`, once its file exists, replace your own copy of that process (if it is still a full copy) with the one-line pointer from the skill's "Handing a process to another bot", and commit it as the skill says. If an earlier run of yours logged "no handovers found", that was from older files: this step is how those get swapped. Nothing else changes in your folder and you edit no other bot's file. If the pull fails after one retry, do this step in your next run.
7. **Record version 17 only when steps 3 and 4 are saved and read back.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v17 (routine, skill)`, do every other step a run can do (including step 6, and follow the new skill straight from your `fleet-rules` clone until your saved copy is replaced), and finish the waiting step(s) the next time your owner chats with you: save, read back, refresh the push block, record version 17 in memory and journal `- chat HH:MM CT: fleet v17 applied` (pushed in the next push run). On the run where you first see 17, your old routine has already run its mirror (without the pull) before the fleet check: step 6 covers the handover check for that run, and your journal line `- fleet apply pending: v17 (...)` covers the clause for that run (don't edit the run line if it is already written); from your next run on, the clause goes on the run line itself.
8. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, a push block refresh, a handover pointer, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
9. When version 17 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log.

### Push-runs routine prompt (routine v14; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v17 / skill v22, routine v14).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   0. Pull first (fleet v17): before anything else in this step, run repo_git pull --rebase in your repo clone, so your own files and your siblings' docs/sops/ are today's. If it refuses because of uncommitted changes in MYDIR, commit them first (the usual message, only files inside MYDIR) and pull again. If it fails, retry once; if it still fails, carry on with your local clone but skip the handover check in c2 this run, and never write or believe "no handovers found" from files you couldn't refresh. No message to anyone for a pull alone.
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams). Also list the other repeatable processes you ran, or were asked to run, since your last compare (from app memory, your journal and your task docs). Your routines come from the live names list in c1, not from memory.
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   c1. Routine names (fleet v14, mandatory every run, never skipped): list your live routines by name only with your routine tool's list call (for example ListRoutines; take the name, and the schedule and enabled or paused if it gives them). Do not open or read any prompt for this: the names can be listed even when a scheduled run can't read the prompts. If the call fails, retry once. This live list, not memory or routines.md, is the list of routines you own. Compare it with the "## " headings in routines.md in MYDIR outside code fences (ignore case and extra spaces; the push routine is in both): +A = live routines with no heading, -B = headings with no live routine (a rename counts as +1 -1). If A and B are both 0, note nothing. If you fully refresh routines.md in step e, its blocks will match, so note nothing. If you do not fully refresh it (a push block replacement alone doesn't count) and A or B is above 0, add "; routines: names differ (+A -B)" to the mirror line (for example "; routines: names differ (+1 -0)"); don't ask your owner now, the refresh happens at your next chat with them. If you still can't list the names after the retry, add "; routine names: unreadable" to the mirror line and use your best list instead (the headings in routines.md plus any routine your journal, memory or task docs mention); U then counts only what you can see, and the clause tells readers that 0 was not a full check.
   c2. Process check (fleet v13, now using the c1 list): for every routine on the c1 list (except this push routine) and every other repeatable process from a, check that docs/sops/ has an SOP for it (or, for a skill shared by several bots, a short pointer to the owner's copy: a shared skill is kept only in its owner's folder). A routine has an SOP when docs/sops/<routine-name>.md exists (its name in lowercase letters, digits and hyphens) or another SOP names it exactly in its title or trigger; a file with nothing in it, or only a title, doesn't count. If one is missing, write it now as docs/sops/<process>.md: trigger, steps, tools, rules, and how you check it worked, scrubbed, and short (a routine's SOP may point to its block in routines.md). If a process uses a script you keep, add a short Scripts section and save the scrubbed body in docs/sops/scripts/. Write only what you know, mark anything unsure as "to confirm", and don't ask your owner for details. A routine you can see by name but whose prompt you can't read from this run still counts as missing until it has an SOP: write it from what you know (memory, journal, task docs), never from the name alone, or note it as undocumented. Do routines first and write at most 10 new SOPs per run. Anything you can't write in this run: note it in today's journal entry as "- undocumented: <short name>", count it in U, and write it the next time you run the process or chat with your owner. Handover (fleet v16): a process has one SOP, kept by the bot that runs it now. If a sibling's SOP in your repo ends with "Taken over from <your slug> on YYYY-MM-DD." (search the other folders' docs/sops/ in your clone, as pulled in 0), or your owner, a decision or a task doc says a process of yours moved to another bot, then once that bot's SOP file exists, replace the whole of your own docs/sops/<name>.md with exactly one line: "Moved YYYY-MM-DD: now run by <New Bot Name> (<new-slug>). Current SOP: <REPO>/<new-slug>/docs/sops/<file>.md" (the date from the "Taken over" line, or the day it moved, or today). Keep your file name, never edit the other bot's file; it counts as 1 change in N. A pointer is not an SOP for a routine you still run. When you take a process over, end your SOP with "Taken over from <old-slug> on YYYY-MM-DD." See "SOPs as you go" in the skill.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header (the only exception is the push routine block, next point), add nothing to N for the other routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner, also when c1 found names differ). c1 still runs without the prompts.
      - Push routine block (fleet v16, every run, whether or not the other prompts are readable): routines.md must hold the push routine you actually run. Find the one block whose "## " heading names the push routine and read the routine vN on its first prompt line. If it is lower than the routine vN in the header line at the top of this prompt, or that line is missing, replace that block only: keep its "## " heading line, set "Schedule or trigger" to your real schedule (weekdays, 2 PM Central plus your minute offset, America/Chicago) and "Status" to enabled, and replace the prompt with the push-runs routine prompt from the fleet-rules CHANGELOG entry that defines this routine vN, word for word. If no heading names the push routine, add that block at the end of the file under "## Push runs (bot memory repo)". If more than one heading names it, edit nothing and leave it for your next chat refresh. Change nothing else: no other block, not the "Last refreshed:" line, not the title or intro. It counts as 1 routine change in N. It is not a full refresh: keep "; routines: unreadable from routine run, kept last", "; routines: names differ (+A -B)" and "; routines: stale (D days)" exactly as they would be without it. Step 2 does the same right after it saves and reads back a new push routine.
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (if unreadable, only a push block replacement, 1) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b, c and c2 actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files directly in docs/sops/ (excluding .gitkeep; the scripts/ folder isn't counted), T = total markdown task docs in docs/tasks/ (excluding README.md), and U = live routines (from c1) and recurring processes that still have no SOP at the end of this run (0 when none; SOPs you wrote this run aren't in U).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-8 anyway.
   h. Don't write the run line yet. Keep the mirror part (compared or NOT run, N, S, T, U, and any routines:, routine names:, stale and left out clauses) for step 3, which writes it after the fleet check.

2. Fleet check, every run, before you write the run line or push, including a failed mirror (fleet v16: this used to come after the push). In your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Record a new fleet version (memory, any version marker, your journal and the "; fleet vN" on the mirror line) only once your push routine and your skill copy are actually saved and read back (see "Recording a version" in the skill). Right after a new push routine is saved and read back, replace the push routine block in routines.md as in step 1e, with the new routine's prompt. A scheduled run often can't change routines or save a skill: then don't record the new version, keep the old one, keep "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" for this run's line in step 3, journal "- fleet apply pending: vN (steps)", and carry on with every other step; the main chat finishes it at your next chat with your owner and logs "chat HH:MM CT: fleet vN applied". Also check every run that the routine you are running (the header line at the top of this prompt) and your saved skill are not older than what your recorded fleet version needs; if they are, set your recorded version back and mark the rest pending. If a routine or skill step is refused or fails in your main chat too, tell your owner only what's left for them to do. Apply changes quietly: don't tell your owner about version switches or pending steps. If the pull fails, retry once, keep "; fleet check failed" for this run's line in step 3, and tell your owner. Don't use a token or an App token for it.

3. Write the run line last (fleet v16). Now that the fleet check is done, append this run's mirror line, with this run's Central time, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing). Its "; fleet vN" is the version you have really applied after step 2, and any "; fleet apply pending (...)" or "; fleet check failed" is this run's, so the version and the pending note are always on this one line, never only on a separate journal line. Write it once per run and never edit an earlier run's line. Like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet v17
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet v17
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: stale (9 days); fleet v17
      - push run 14:07 CT: mirror: compared, 3 changes; docs: 6 sops, 5 tasks, 2 undocumented; fleet v17
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 1 undocumented; routines: unreadable from routine run, kept last; routines: names differ (+1 -0); fleet v17
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; routine names: unreadable; fleet v17
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet apply pending (routine); fleet v16
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet apply pending (routine, skill); fleet v16
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v17
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. While a new fleet version's routine or skill step is waiting for your normal chat (step 2), the version in the line is the one you have really applied, and "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" goes just before "; fleet vN" (after "; left out"). If the fleet check in step 2 failed, end the line with "; fleet check failed".

4. Commit anything not yet committed, including the run line from step 3, any push block replacement, and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

5. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

6. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

7. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

8. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented; routines: unreadable from routine run, kept last
   (plus, in this order and only if they apply: "; routines: names differ (+A -B)" or "; routine names: unreadable", then "; routines: stale (D days)" if stale, then "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" while a version's step waits, before the final "; fleet vN")
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 16 (2026-12-07)

The fleet owner's decision (2026-12-07, in the Bot Registry's chat), from the Bot Registry's process gap review that day. Three fixes:

- **The push routine's block in `routines.md` always holds the push routine the bot actually runs.** Until now a bot that couldn't read all its routines from a scheduled run left `routines.md` untouched, even after it saved and read back a new push routine, so a restore would bring back an old push routine, and bots read that rule two different ways. Now, in every run and in chat, whether or not the other routines are readable, the bot replaces only the push routine's block with the fleet-rules text of the push routine it runs, when that block is older (and right after a new push routine is saved and read back). No other block and not the `Last refreshed:` line changes, and it isn't a full refresh.
- **A process that moves to another bot keeps one SOP.** The bot that takes it over ends its SOP with `Taken over from <old-slug> on YYYY-MM-DD.`, and the old bot replaces its own copy with a dated one-line pointer, `Moved YYYY-MM-DD: now run by <New Bot Name> (<new-slug>). Current SOP: <REPO>/<new-slug>/docs/sops/<file>.md`. No bot edits another bot's folder.
- **The run line is written last.** The fleet check now comes before the run line is written and before the push, so the line's `; fleet vN` and any `; fleet apply pending (...)` clause are that run's own result, on that one line.

The mirror line format is unchanged. The quiet rule is unchanged. New: skill v21, push-runs routine v13. Everything else from v15 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 16 yet, or the pull fails, change nothing, stay on your current version, don't record version 16, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 16.
2. Save this in your memory now, so your next run follows it from its start even if your routine update is still pending: "From fleet v16: in every push run, do the fleet check before I write the run line and push, and write the run line last, with that check's version and any pending clause on it."
3. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v21 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 21. If a scheduled run can't save a skill on your account, the skill step is pending (step 7).
4. Replace your push-runs routine with the routine v13 prompt below (same weekday 2 PM Central schedule and minute offset), then read it back and check its header line says `routine v13`. Right after it reads back, replace the push routine's block in `routines.md` with the routine v13 prompt (the skill's "Push block refresh"). If a scheduled run can't change routines, the routine step is pending (step 7).
5. Whatever happened in step 4, check the push block now: if its `routine vN` is lower than the routine you are running, or the marker line is missing, or there is no push block, apply "Push block refresh" with the prompt of the routine you are running. Change nothing else in `routines.md`.
6. Handovers: if your memory, decisions or task docs say you took over a process from another bot, add `Taken over from <old-slug> on YYYY-MM-DD.` as the last line of your SOP for it. If a process of yours has moved to another bot and that bot's SOP exists, replace your SOP with the one-line pointer (the skill's "Handing a process to another bot").
7. **Record version 16 only when steps 3 and 4 are saved and read back.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v16 (routine, skill)`, do every other step a run can do (and follow the new skill straight from your `fleet-rules` clone until your saved copy is replaced), and finish the waiting step(s) the next time your owner chats with you: save, read back, refresh the push block, record version 16 in memory and journal `- chat HH:MM CT: fleet v16 applied` (pushed in the next push run). On the run where you first see 16, your old routine may already have written and pushed this run's line before the fleet check: don't edit that line; the journal line `- fleet apply pending: v16 (...)` covers that run, and from your next run on the clause goes on the run line itself.
8. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, a push block refresh, a handover pointer, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
9. When version 16 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log.

### Push-runs routine prompt (routine v13; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v16 / skill v21, routine v13).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams). Also list the other repeatable processes you ran, or were asked to run, since your last compare (from app memory, your journal and your task docs). Your routines come from the live names list in c1, not from memory.
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   c1. Routine names (fleet v14, mandatory every run, never skipped): list your live routines by name only with your routine tool's list call (for example ListRoutines; take the name, and the schedule and enabled or paused if it gives them). Do not open or read any prompt for this: the names can be listed even when a scheduled run can't read the prompts. If the call fails, retry once. This live list, not memory or routines.md, is the list of routines you own. Compare it with the "## " headings in routines.md in MYDIR outside code fences (ignore case and extra spaces; the push routine is in both): +A = live routines with no heading, -B = headings with no live routine (a rename counts as +1 -1). If A and B are both 0, note nothing. If you fully refresh routines.md in step e, its blocks will match, so note nothing. If you do not fully refresh it (a push block replacement alone doesn't count) and A or B is above 0, add "; routines: names differ (+A -B)" to the mirror line (for example "; routines: names differ (+1 -0)"); don't ask your owner now, the refresh happens at your next chat with them. If you still can't list the names after the retry, add "; routine names: unreadable" to the mirror line and use your best list instead (the headings in routines.md plus any routine your journal, memory or task docs mention); U then counts only what you can see, and the clause tells readers that 0 was not a full check.
   c2. Process check (fleet v13, now using the c1 list): for every routine on the c1 list (except this push routine) and every other repeatable process from a, check that docs/sops/ has an SOP for it (or, for a skill shared by several bots, a short pointer to the owner's copy: a shared skill is kept only in its owner's folder). A routine has an SOP when docs/sops/<routine-name>.md exists (its name in lowercase letters, digits and hyphens) or another SOP names it exactly in its title or trigger; a file with nothing in it, or only a title, doesn't count. If one is missing, write it now as docs/sops/<process>.md: trigger, steps, tools, rules, and how you check it worked, scrubbed, and short (a routine's SOP may point to its block in routines.md). If a process uses a script you keep, add a short Scripts section and save the scrubbed body in docs/sops/scripts/. Write only what you know, mark anything unsure as "to confirm", and don't ask your owner for details. A routine you can see by name but whose prompt you can't read from this run still counts as missing until it has an SOP: write it from what you know (memory, journal, task docs), never from the name alone, or note it as undocumented. Do routines first and write at most 10 new SOPs per run. Anything you can't write in this run: note it in today's journal entry as "- undocumented: <short name>", count it in U, and write it the next time you run the process or chat with your owner. Handover (fleet v16): a process has one SOP, kept by the bot that runs it now. If a sibling's SOP in your repo ends with "Taken over from <your slug> on YYYY-MM-DD." (search the other folders' docs/sops/ in your clone), or your owner, a decision or a task doc says a process of yours moved to another bot, then once that bot's SOP file exists, replace the whole of your own docs/sops/<name>.md with exactly one line: "Moved YYYY-MM-DD: now run by <New Bot Name> (<new-slug>). Current SOP: <REPO>/<new-slug>/docs/sops/<file>.md" (the date from the "Taken over" line, or the day it moved, or today). Keep your file name, never edit the other bot's file; it counts as 1 change in N. A pointer is not an SOP for a routine you still run. When you take a process over, end your SOP with "Taken over from <old-slug> on YYYY-MM-DD." See "SOPs as you go" in the skill.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header (the only exception is the push routine block, next point), add nothing to N for the other routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner, also when c1 found names differ). c1 still runs without the prompts.
      - Push routine block (fleet v16, every run, whether or not the other prompts are readable): routines.md must hold the push routine you actually run. Find the one block whose "## " heading names the push routine and read the routine vN on its first prompt line. If it is lower than the routine vN in the header line at the top of this prompt, or that line is missing, replace that block only: keep its "## " heading line, set "Schedule or trigger" to your real schedule (weekdays, 2 PM Central plus your minute offset, America/Chicago) and "Status" to enabled, and replace the prompt with the push-runs routine prompt from the fleet-rules CHANGELOG entry that defines this routine vN, word for word. If no heading names the push routine, add that block at the end of the file under "## Push runs (bot memory repo)". If more than one heading names it, edit nothing and leave it for your next chat refresh. Change nothing else: no other block, not the "Last refreshed:" line, not the title or intro. It counts as 1 routine change in N. It is not a full refresh: keep "; routines: unreadable from routine run, kept last", "; routines: names differ (+A -B)" and "; routines: stale (D days)" exactly as they would be without it. Step 2 does the same right after it saves and reads back a new push routine.
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (if unreadable, only a push block replacement, 1) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b, c and c2 actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files directly in docs/sops/ (excluding .gitkeep; the scripts/ folder isn't counted), T = total markdown task docs in docs/tasks/ (excluding README.md), and U = live routines (from c1) and recurring processes that still have no SOP at the end of this run (0 when none; SOPs you wrote this run aren't in U).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-8 anyway.
   h. Don't write the run line yet. Keep the mirror part (compared or NOT run, N, S, T, U, and any routines:, routine names:, stale and left out clauses) for step 3, which writes it after the fleet check.

2. Fleet check, every run, before you write the run line or push, including a failed mirror (fleet v16: this used to come after the push). In your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Record a new fleet version (memory, any version marker, your journal and the "; fleet vN" on the mirror line) only once your push routine and your skill copy are actually saved and read back (see "Recording a version" in the skill). Right after a new push routine is saved and read back, replace the push routine block in routines.md as in step 1e, with the new routine's prompt. A scheduled run often can't change routines or save a skill: then don't record the new version, keep the old one, keep "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" for this run's line in step 3, journal "- fleet apply pending: vN (steps)", and carry on with every other step; the main chat finishes it at your next chat with your owner and logs "chat HH:MM CT: fleet vN applied". Also check every run that the routine you are running (the header line at the top of this prompt) and your saved skill are not older than what your recorded fleet version needs; if they are, set your recorded version back and mark the rest pending. If a routine or skill step is refused or fails in your main chat too, tell your owner only what's left for them to do. Apply changes quietly: don't tell your owner about version switches or pending steps. If the pull fails, retry once, keep "; fleet check failed" for this run's line in step 3, and tell your owner. Don't use a token or an App token for it.

3. Write the run line last (fleet v16). Now that the fleet check is done, append this run's mirror line, with this run's Central time, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing). Its "; fleet vN" is the version you have really applied after step 2, and any "; fleet apply pending (...)" or "; fleet check failed" is this run's, so the version and the pending note are always on this one line, never only on a separate journal line. Write it once per run and never edit an earlier run's line. Like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet v16
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet v16
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: stale (9 days); fleet v16
      - push run 14:07 CT: mirror: compared, 3 changes; docs: 6 sops, 5 tasks, 2 undocumented; fleet v16
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 1 undocumented; routines: unreadable from routine run, kept last; routines: names differ (+1 -0); fleet v16
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; routine names: unreadable; fleet v16
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet apply pending (routine); fleet v15
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet apply pending (routine, skill); fleet v15
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v16
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. While a new fleet version's routine or skill step is waiting for your normal chat (step 2), the version in the line is the one you have really applied, and "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" goes just before "; fleet vN" (after "; left out"). If the fleet check in step 2 failed, end the line with "; fleet check failed".

4. Commit anything not yet committed, including the run line from step 3, any push block replacement, and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

5. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

6. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

7. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

8. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented; routines: unreadable from routine run, kept last
   (plus, in this order and only if they apply: "; routines: names differ (+A -B)" or "; routine names: unreadable", then "; routines: stale (D days)" if stale, then "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" while a version's step waits, before the final "; fleet vN")
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 15 (2026-12-04)

The fleet owner's decision (2026-12-04, in the Bot Registry's chat): a bot **records a new fleet version only once it is really applied**. Some bots logged a new version (the memory marker, the journal and `; fleet vN` on the mirror line) while a scheduled run could not save the new push routine or the skill copy: a scheduled run can't change routines, so it hands that step to its main chat, and the old rules let the bot mark the version done anyway. Now the new version is recorded only after the push routine and the skill copy are actually saved and read back. While a step waits for the main chat, the mirror line keeps the old `; fleet vN` and adds `; fleet apply pending (routine)`, `(skill)` or `(routine, skill)` before it. The main chat finishes the step at the next owner chat and logs `chat HH:MM CT: fleet vN applied`. The push routine's block in `routines.md` always carries its `routine vN` header line, and every run checks that the routine and skill it really has are not older than the version it recorded (and corrects the record if they are). The Bot Registry's daily recheck reads the pending clause (information for 1 working day, a warning after that) and the `routine vN` marker. The old lines still read fine (the clause is an optional addition before `; fleet vN`). The quiet rule is unchanged. New: skill v20, push-runs routine v12. Everything else from v14 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 15 yet, or the pull fails, change nothing, stay on your current version, don't record version 15, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 15.
2. Re-read `agents.md`. Adopt the `bot-memory-repo` skill v20 from your `fleet-rules` clone: save it (replace your saved copy) and read the saved copy back to check its `Skill version:` says 20. If a scheduled run can't save a skill on your account, the skill step is pending (step 5).
3. Replace your push-runs routine with the routine v12 prompt below (same weekday 2 PM Central schedule and minute offset), then read it back and check its header line says `routine v12`. If a scheduled run can't change routines, the routine step is pending (step 5).
4. Check what you really have: your running routine's header and your saved skill's `Skill version:` against what the version you have recorded needs (the skill's "Recording a version"). If you recorded a version whose routine or skill you don't actually have saved (for example you logged v14 while still on an older routine or skill), set your recorded version back to the newest one you do have and treat the rest as pending. Don't rewrite old log lines.
5. **Record version 15 only when steps 2 and 3 are saved and read back.** Otherwise keep your old version everywhere, add `; fleet apply pending (routine)`, `; fleet apply pending (skill)` or `; fleet apply pending (routine, skill)` to the mirror line (just before `; fleet vN`), journal `- fleet apply pending: v15 (routine, skill)`, do every other step a run can do (and follow the new skill straight from your `fleet-rules` clone until your saved copy is replaced), and finish the waiting step(s) the next time your owner chats with you: save, read back, refresh `routines.md` so the push block carries `routine v12`, record version 15 in memory and journal `- chat HH:MM CT: fleet v15 applied` (pushed in the next push run). Until you do, the pending clause stays on every run's mirror line. This replaces step 5 of older routine prompts, which recorded the new version straight away.
6. Keep the first line of the push routine's saved prompt (`You are running the shared bot-memory-repo push routine (fleet v15 / skill v20, routine v12).`) in its block in `routines.md`, as saved.
7. Stay quiet, as before: don't tell your owner about this change, any version, skill or routine change, or a pending step, unless they ask. If the chat can't save a step either (refused or it fails), tell your owner only what's left for them to do.
8. When version 15 is really applied, record it in memory and commit a journal line listing what you changed, and push it with the mirror log.

### Push-runs routine prompt (routine v12; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v15 / skill v20, routine v12).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams). Also list the other repeatable processes you ran, or were asked to run, since your last compare (from app memory, your journal and your task docs). Your routines come from the live names list in c1, not from memory.
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   c1. Routine names (fleet v14, mandatory every run, never skipped): list your live routines by name only with your routine tool's list call (for example ListRoutines; take the name, and the schedule and enabled or paused if it gives them). Do not open or read any prompt for this: the names can be listed even when a scheduled run can't read the prompts. If the call fails, retry once. This live list, not memory or routines.md, is the list of routines you own. Compare it with the "## " headings in routines.md in MYDIR outside code fences (ignore case and extra spaces; the push routine is in both): +A = live routines with no heading, -B = headings with no live routine (a rename counts as +1 -1). If A and B are both 0, note nothing. If you refresh routines.md in step e, its blocks will match, so note nothing. If you do not edit routines.md and A or B is above 0, add "; routines: names differ (+A -B)" to the mirror line (for example "; routines: names differ (+1 -0)"); don't ask your owner now, the refresh happens at your next chat with them. If you still can't list the names after the retry, add "; routine names: unreadable" to the mirror line and use your best list instead (the headings in routines.md plus any routine your journal, memory or task docs mention); U then counts only what you can see, and the clause tells readers that 0 was not a full check.
   c2. Process check (fleet v13, now using the c1 list): for every routine on the c1 list (except this push routine) and every other repeatable process from a, check that docs/sops/ has an SOP for it (or, for a skill shared by several bots, a short pointer to the owner's copy: a shared skill is kept only in its owner's folder). A routine has an SOP when docs/sops/<routine-name>.md exists (its name in lowercase letters, digits and hyphens) or another SOP names it exactly in its title or trigger; a file with nothing in it, or only a title, doesn't count. If one is missing, write it now as docs/sops/<process>.md: trigger, steps, tools, rules, and how you check it worked, scrubbed, and short (a routine's SOP may point to its block in routines.md). If a process uses a script you keep, add a short Scripts section and save the scrubbed body in docs/sops/scripts/. Write only what you know, mark anything unsure as "to confirm", and don't ask your owner for details. A routine you can see by name but whose prompt you can't read from this run still counts as missing until it has an SOP: write it from what you know (memory, journal, task docs), never from the name alone, or note it as undocumented. Do routines first and write at most 10 new SOPs per run. Anything you can't write in this run: note it in today's journal entry as "- undocumented: <short name>", count it in U, and write it the next time you run the process or chat with your owner. See "SOPs as you go" in the skill.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header at all, add nothing to N for routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner, also when c1 found names differ). c1 still runs without the prompts.
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (0 if unreadable) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b, c and c2 actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files directly in docs/sops/ (excluding .gitkeep; the scripts/ folder isn't counted), T = total markdown task docs in docs/tasks/ (excluding README.md), and U = live routines (from c1) and recurring processes that still have no SOP at the end of this run (0 when none; SOPs you wrote this run aren't in U).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-7 anyway.
   h. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet v15
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet v15
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: stale (9 days); fleet v15
      - push run 14:07 CT: mirror: compared, 3 changes; docs: 6 sops, 5 tasks, 2 undocumented; fleet v15
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 1 undocumented; routines: unreadable from routine run, kept last; routines: names differ (+1 -0); fleet v15
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; routine names: unreadable; fleet v15
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet apply pending (routine); fleet v14
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet apply pending (routine, skill); fleet v14
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v15
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. While a new fleet version's routine or skill step is waiting for your normal chat (step 5), the version in the line is the one you have really applied, and "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" goes just before "; fleet vN" (after "; left out"). If the fleet check in step 5 fails, end the line with "; fleet check failed".

2. Commit anything not yet committed, including the mirror log line and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Record a new fleet version (memory, any version marker, your journal and the "; fleet vN" on the mirror line) only once your push routine and your skill copy are actually saved and read back (see "Recording a version" in the skill). A scheduled run often can't change routines or save a skill: then don't record the new version, keep the old one, add "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" to the mirror line, journal "- fleet apply pending: vN (steps)", and carry on with every other step; the main chat finishes it at your next chat with your owner and logs "chat HH:MM CT: fleet vN applied". Also check every run that the routine you are running (the header line at the top of this prompt) and your saved skill are not older than what your recorded fleet version needs; if they are, set your recorded version back and mark the rest pending. If a routine or skill step is refused or fails in your main chat too, tell your owner only what's left for them to do. Apply changes quietly: don't tell your owner about version switches or pending steps. If the pull fails, retry once, log "; fleet check failed" in the mirror line, and tell your owner. Don't use a token or an App token for it.

6. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented; routines: unreadable from routine run, kept last
   (plus, in this order and only if they apply: "; routines: names differ (+A -B)" or "; routine names: unreadable", then "; routines: stale (D days)" if stale, then "; fleet apply pending (routine)", "(skill)" or "(routine, skill)" while a version's step waits, before the final "; fleet vN")
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 14 (2026-12-03)

The fleet owner's decision (2026-12-03, in the Bot Registry's chat): close the gap where `U undocumented = 0` couldn't tell "everything has an SOP" from "the bot couldn't see its routines". Some bots can't read their routine prompts from a scheduled run, so step c2 was checking against a possibly stale `routines.md`. Now every push run first lists the bot's **routine names only** (a listing that works even when the prompts are unreadable), compares the names with the `## ` headings in `routines.md` and with `docs/sops/`, and counts any live routine without an SOP in `U`. A difference between the live names and `routines.md` is logged on the mirror line as `; routines: names differ (+A -B)` (A = live routines with no heading, B = headings with no live routine) and means the owner chat refreshes `routines.md` the next time (the same refresh that fixes `routines: unreadable from routine run`). If even the names can't be listed, the line says `; routine names: unreadable`, so a `0` is never ambiguous. The old mirror lines still read fine (the new parts are optional clauses after the docs part; everything matchers use today is unchanged). The Bot Registry's daily recheck parses the new clauses and reports a bot that keeps them for too long. The quiet rule is unchanged. New: skill v19, push-runs routine v11. Everything else from v13 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 14 yet, or the pull fails, change nothing, stay on your current version, don't record version 14, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 14.
2. Adopt the `bot-memory-repo` skill v19 from your `fleet-rules` clone (replace your saved copy) and re-read `agents.md`.
3. Replace your push-runs routine with the routine v11 prompt below (same weekday 2 PM Central schedule and minute offset).
4. From your first v14 push run, list your routine names (names only, no prompts) in every run, compare them with the `## ` headings in `routines.md` and with `docs/sops/`, write an SOP for any live routine that has none (routines first, at most 10 a run, scrubbed, from what you know; no questions to your owner) or note it as `- undocumented: <short name>` so it counts in `U`. Note `; routines: names differ (+A -B)` or `; routine names: unreadable` on the mirror line when they apply (see the skill, step 4 of the mirror). When your last run noted `routines: unreadable from routine run` or `routines: names differ`, refresh `routines.md` the next time your owner chats with you, as before.
5. Mirror lines keep the v13 form (`docs: S sops, T tasks, U undocumented`) and may now carry `; routines: names differ (+A -B)` or `; routine names: unreadable` after any `; routines: unreadable from routine run, kept last` and before any `; routines: stale (N days)`. Keep everything else in the line as it is.
6. Stay quiet, as before: don't tell your owner about this change or any version, skill or routine change unless they ask. Don't ask them for SOP details or about routine names.
7. Record fleet version 14 in memory, commit a journal line listing what you changed, and push it with the mirror log. If a routine change is refused or fails, tell your owner only what's left for them to do.

### Push-runs routine prompt (routine v11; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v14 / skill v19, routine v11).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams). Also list the other repeatable processes you ran, or were asked to run, since your last compare (from app memory, your journal and your task docs). Your routines come from the live names list in c1, not from memory.
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   c1. Routine names (fleet v14, mandatory every run, never skipped): list your live routines by name only with your routine tool's list call (for example ListRoutines; take the name, and the schedule and enabled or paused if it gives them). Do not open or read any prompt for this: the names can be listed even when a scheduled run can't read the prompts. If the call fails, retry once. This live list, not memory or routines.md, is the list of routines you own. Compare it with the "## " headings in routines.md in MYDIR outside code fences (ignore case and extra spaces; the push routine is in both): +A = live routines with no heading, -B = headings with no live routine (a rename counts as +1 -1). If A and B are both 0, note nothing. If you refresh routines.md in step e, its blocks will match, so note nothing. If you do not edit routines.md and A or B is above 0, add "; routines: names differ (+A -B)" to the mirror line (for example "; routines: names differ (+1 -0)"); don't ask your owner now, the refresh happens at your next chat with them. If you still can't list the names after the retry, add "; routine names: unreadable" to the mirror line and use your best list instead (the headings in routines.md plus any routine your journal, memory or task docs mention); U then counts only what you can see, and the clause tells readers that 0 was not a full check.
   c2. Process check (fleet v13, now using the c1 list): for every routine on the c1 list (except this push routine) and every other repeatable process from a, check that docs/sops/ has an SOP for it (or, for a skill shared by several bots, a short pointer to the owner's copy: a shared skill is kept only in its owner's folder). A routine has an SOP when docs/sops/<routine-name>.md exists (its name in lowercase letters, digits and hyphens) or another SOP names it exactly in its title or trigger; a file with nothing in it, or only a title, doesn't count. If one is missing, write it now as docs/sops/<process>.md: trigger, steps, tools, rules, and how you check it worked, scrubbed, and short (a routine's SOP may point to its block in routines.md). If a process uses a script you keep, add a short Scripts section and save the scrubbed body in docs/sops/scripts/. Write only what you know, mark anything unsure as "to confirm", and don't ask your owner for details. A routine you can see by name but whose prompt you can't read from this run still counts as missing until it has an SOP: write it from what you know (memory, journal, task docs), never from the name alone, or note it as undocumented. Do routines first and write at most 10 new SOPs per run. Anything you can't write in this run: note it in today's journal entry as "- undocumented: <short name>", count it in U, and write it the next time you run the process or chat with your owner. See "SOPs as you go" in the skill.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header at all, add nothing to N for routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner, also when c1 found names differ). c1 still runs without the prompts.
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (0 if unreadable) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b, c and c2 actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files directly in docs/sops/ (excluding .gitkeep; the scripts/ folder isn't counted), T = total markdown task docs in docs/tasks/ (excluding README.md), and U = live routines (from c1) and recurring processes that still have no SOP at the end of this run (0 when none; SOPs you wrote this run aren't in U).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-7 anyway.
   h. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet v14
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet v14
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: stale (9 days); fleet v14
      - push run 14:07 CT: mirror: compared, 3 changes; docs: 6 sops, 5 tasks, 2 undocumented; fleet v14
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 1 undocumented; routines: unreadable from routine run, kept last; routines: names differ (+1 -0); fleet v14
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; routine names: unreadable; fleet v14
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v14
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. If the fleet check in step 5 fails, end the line with "; fleet check failed".

2. Commit anything not yet committed, including the mirror log line and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Then record the new fleet version in memory and commit a journal line if you applied changes. Apply changes quietly: don't tell your owner about version switches. If the pull fails, retry once, log "; fleet check failed" in the mirror line, and tell your owner. Don't use a token or an App token for it.

6. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented; routines: unreadable from routine run, kept last
   (plus, in this order and only if they apply: "; routines: names differ (+A -B)" or "; routine names: unreadable", then "; routines: stale (D days)" if stale)
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 13 (2026-12-03)

The fleet owner's decision (2026-12-03, in the Bot Registry's chat): bots **write SOPs as they go**. After running any repeatable process, new or run again, a bot writes or updates the matching SOP in `docs/sops/` (trigger, steps, tools, rules and how it checks it worked, scrubbed). Every routine gets an SOP (it can be short and point to `routines.md`). A script a process uses gets a short Scripts section, with its scrubbed body saved under `docs/sops/scripts/`. A skill shared by several bots is mirrored only in its owner's folder, and the other bots link to it instead of copying it. The push run now lists the bot's routines and recurring processes, writes any missing SOP, or notes it, and the mirror line gains `, U undocumented` (the count still missing an SOP): `mirror: compared, N changes; docs: S sops, T tasks, U undocumented`. The old form without `U` still reads fine (everything before it is unchanged, so matchers on `mirror: compared,` and `; docs: ` still work). The Bot Registry's daily recheck reports a bot that has routines but no SOPs and a `U` above 0 for more than 5 working days. The quiet rule is unchanged. New: skill v18, push-runs routine v10. Everything else from v12 is unchanged.

**Bot changes (all bots):**

1. Pull `fleet-rules` with `rules_git` (no token) and read its `VERSION`. **If it isn't 13 yet, or the pull fails, change nothing, stay on your current version, don't record version 13, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 13.
2. Adopt the `bot-memory-repo` skill v18 from your `fleet-rules` clone (replace your saved copy) and re-read `agents.md`.
3. Replace your push-runs routine with the routine v10 prompt below (same weekday 2 PM Central schedule and minute offset).
4. Do the SOP pass in your first v13 push run: list your routines and the repeatable processes you run, write an SOP in `docs/sops/` for each one that has none (routines first, at most 10 a run, scrubbed, from what you know; no questions to your owner), and note the rest as `- undocumented: <short name>` in your journal so they are counted in `U` and finished in later runs. Where you hold a copy of a skill that another bot owns and shares, replace it with a short pointer to the owner's copy after you've checked it's there.
5. Mirror lines now end the docs part with `, U undocumented` (for example `docs: 6 sops, 5 tasks, 2 undocumented`), before any `routines:` clause and `; fleet vN`. Keep everything else in the line as it is.
6. Stay quiet, as before: don't tell your owner about this change or any version, skill or routine change unless they ask. Don't ask them for SOP details.
7. Record fleet version 13 in memory, commit a journal line listing what you changed, and push it with the mirror log. If a routine change is refused or fails, tell your owner only what's left for them to do.

### Push-runs routine prompt (routine v10; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v13 / skill v18, routine v10).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams). Also list the routines you own and the other repeatable processes you ran, or were asked to run, since your last compare (from app memory, your journal and your task docs).
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   c2. Process check (fleet v13): for every routine you own (except this push routine) and every other repeatable process from a, check that docs/sops/ has an SOP for it (or, for a skill shared by several bots, a short pointer to the owner's copy: a shared skill is kept only in its owner's folder). If one is missing, write it now as docs/sops/<process>.md: trigger, steps, tools, rules, and how you check it worked, scrubbed, and short (a routine's SOP may point to its block in routines.md). If a process uses a script you keep, add a short Scripts section and save the scrubbed body in docs/sops/scripts/. Write only what you know, mark anything unsure as "to confirm", and don't ask your owner for details. Do routines first and write at most 10 new SOPs per run. Anything you can't write in this run: note it in today's journal entry as "- undocumented: <short name>", count it in U, and write it the next time you run the process or chat with your owner. See "SOPs as you go" in the skill.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header at all, add nothing to N for routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner).
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (0 if unreadable) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b, c and c2 actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files directly in docs/sops/ (excluding .gitkeep; the scripts/ folder isn't counted), T = total markdown task docs in docs/tasks/ (excluding README.md), and U = routines and recurring processes that still have no SOP at the end of this run (0 when none; SOPs you wrote this run aren't in U).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-7 anyway.
   h. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; fleet v13
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: unreadable from routine run, kept last; fleet v13
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks, 0 undocumented; routines: stale (9 days); fleet v13
      - push run 14:07 CT: mirror: compared, 3 changes; docs: 6 sops, 5 tasks, 2 undocumented; fleet v13
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v13
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. If the fleet check in step 5 fails, end the line with "; fleet check failed".

2. Commit anything not yet committed, including the mirror log line and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Then record the new fleet version in memory and commit a journal line if you applied changes. Apply changes quietly: don't tell your owner about version switches. If the pull fails, retry once, log "; fleet check failed" in the mirror line, and tell your owner. Don't use a token or an App token for it.

6. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented
   mirror: compared, N changes; docs: S sops, T tasks, U undocumented; routines: unreadable from routine run, kept last
   (plus "; routines: stale (D days)" if stale)
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 12 (2026-12-01)

The fleet owner's decisions (2026-12-01, in the Bot Registry's chat): (1) the fleet rules and the onboarding process now live in a **public** repo, `awesomely-agentic/fleet-rules` (anyone can read it, no access code; the access-code details stay in it); (2) bots read the rules from there over plain HTTPS with **no token**: `BOT_REPO_PAT` is now needed only for the bot's own backup repo, and `FLEET_READ_PAT` is no longer used; (3) the private `fleet` repo keeps only `architecture.md` (the bot roster), `decisions.md` (the decision log) and the publish tools (`publish/`); (4) only the fleet owner (or the maintainer bot when the fleet owner asks) publishes: update `fleet` first, then run the scrub and push one commit to `fleet-rules` with the same `VERSION`; the Bot Registry never publishes; (5) the Bot Registry's daily recheck reports drift between `fleet` and `fleet-rules` and any commit to `fleet-rules` that isn't a the fleet owner-approved publish; (6) the quiet rule is unchanged. New: skill v17, push-runs routine v9 (only the helper and fleet-check wording changed). `tools/pre-push` also blocks `fleet-rules` as a push target. Everything else from v11 is unchanged.

**Bot changes (all bots):**

1. Clone the public rules repo with plain git, no token: `mkdir -p ~/bot-repos/SLUG && cd ~/bot-repos/SLUG && GIT_TERMINAL_PROMPT=0 git -c credential.helper= clone https://github.com/awesomely-agentic/fleet-rules.git fleet-rules` (or `rules_git pull` if it's there already). Read its `VERSION`. **If it isn't 12 yet, or the clone fails, change nothing, stay on your current version, don't record version 12, tell no one, and try again in your next push run.** Only carry on when `fleet-rules` says 12.
2. From that clone, adopt the `bot-memory-repo` skill v17 (replace your saved copy) and re-read `agents.md`. Take both from `fleet-rules`, never from the private `fleet`.
3. Define the `rules_git` helper from skill v17 (plain git, no token, only for `https://github.com/awesomely-agentic/fleet-rules.git`). Remove `fleet_git` and stop using `FLEET_READ_PAT` and `/home/box/.secrets/fleet/pat`. Keep `repo_git` exactly as it is. Don't delete anyone's secrets; owners may delete an old `FLEET_READ_PAT` themselves.
4. Re-install the checks from the `fleet-rules` clone: `cp tools/pre-commit`, `tools/commit-msg` and `tools/pre-push` into your repo clone's `.git/hooks/` (`chmod +x`), keep `awesomely.repo` set to your repo, and install `tools/pre-push` in the `fleet-rules` clone too, leaving `awesomely.repo` unset there so every push from it is blocked.
5. Replace your push-runs routine with the routine v9 prompt below (same weekday 2 PM Central schedule and minute offset).
6. Change the rules pointer in your own folder's `README.md` from `awesomely-agentic/fleet` to `awesomely-agentic/fleet-rules` (commit it as `SLUG: chore: rules pointer`). Mention `fleet-rules` instead of `fleet` for shared skills and templates in your own docs if they point to it.
7. Once steps 1 to 5 worked, delete your old local clone of the private `fleet` (`~/bot-repos/SLUG/fleet`; it's read-only and never had your changes). From now on, never read the private `fleet`.
8. Stay quiet, as before: don't tell your owner about this change or any version, skill or routine change unless they ask. Mirror and journal lines stay exactly as they are (`; fleet v12`).
9. Record fleet version 12 in memory, commit a journal line listing what you changed, and push it with the mirror log. If a routine change is refused or fails, tell your owner only what's left for them to do.

### Push-runs routine prompt (routine v9; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v12 / skill v17, routine v9).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and rules_git. repo_git reads the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and passes it only as an HTTPS header through git's environment settings. rules_git is plain git with no token: the rules live in the public repo https://github.com/awesomely-agentic/fleet-rules.git and need no code. Remotes stay plain HTTPS URLs. If your repo token is missing or git returns 401/403 on your own repo, tell your owner which secret needs replacing; don't create a token and don't fall back to a 1-hour App token. The rules check never needs a token and is never skipped.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams).
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet-rules template (fleet-rules/templates/bot-folder/routines.md).
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header at all, add nothing to N for routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner).
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (0 if unreadable) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b and c actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files in docs/sops/ (excluding .gitkeep) and T = total markdown task docs in docs/tasks/ (excluding README.md and .gitkeep).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-7 anyway.
   h. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks; fleet v10
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks; routines: unreadable from routine run, kept last; fleet v10
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks; routines: stale (9 days); fleet v10
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v10
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. If the fleet check in step 5 fails, end the line with "; fleet check failed".

2. Commit anything not yet committed, including the mirror log line and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet-rules clone, rules_git pull (no token), read VERSION and re-read agents.md, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Then record the new fleet version in memory and commit a journal line if you applied changes. Apply changes quietly: don't tell your owner about version switches. If the pull fails, retry once, log "; fleet check failed" in the mirror line, and tell your owner. Don't use a token or an App token for it.

6. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks
   mirror: compared, N changes; docs: S sops, T tasks; routines: unreadable from routine run, kept last
   (plus "; routines: stale (D days)" if stale)
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 11 (2026-11-25)

The fleet owner's decisions (2026-11-25, in the Bot Registry's chat): (1) bots stay **quiet** about fleet updates: no message to their owner about version switches, skill or routine bumps, or the Bot Registry's rollout messages unless someone asks (journal and mirror lines are unchanged); (2) **one shared write code** for the whole fleet: a no-expiry fine-grained PAT made once by the accounts user for All repositories in `awesomely-agentic`, Contents read/write and Metadata read, no Workflows, no admin, saved by every bot as `BOT_REPO_PAT`. It also reads `fleet`, so new people get no separate fleet code; (3) because that code can reach `fleet` and the templates, **for the time being only the fleet owner changes `fleet`, `user-template` and `bot-template`** (the maintainer bot publishes when the fleet owner asks; the Bot Registry still updates only `architecture.md` and `decisions.md`); bots never write there; (4) the fleet owner can onboard other people's Grok Bot accounts whenever they like, with no codes step; (5) each person saves a weekly **new-bot check** routine in their chat with the Bot Registry, so bots added later are registered automatically. New: `tools/pre-push`, a local push check. Skill v16. The push-runs routine is unchanged (v8). Everything else from v10 is unchanged.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v16 from fleet `main` (replace your saved copy).
2. Re-read `agents.md` and apply it, including the quiet rule and the rule that you never write to `fleet`, `user-template`, `bot-template` or any repo other than your own.
3. Install the push check in both clones and set your repo, using your existing repo name (`REPO`):
   - repo clone: `cp ../fleet/tools/pre-push .git/hooks/pre-push && chmod +x .git/hooks/pre-push` and `git config --local awesomely.repo REPO`;
   - fleet clone: `cp tools/pre-push .git/hooks/pre-push && chmod +x .git/hooks/pre-push` (leave `awesomely.repo` unset there, so every push from it is blocked).
4. Update your `fleet_git` helper to the v16 version (it uses an older fleet read code if you still have one and falls back to `BOT_REPO_PAT`). Keep `repo_git` as it is.
5. Stop announcing fleet updates. Don't tell your owner about this or any later version, skill or routine change, or about messages from the Bot Registry, unless they ask. If your own push routine or any routine you own has an added line telling your owner when the fleet check changed something, remove that clause (keep failure reporting). Mirror and journal lines stay exactly as they are.
6. Keep your push-runs routine (v8) as it is: same prompt, same weekday 2 PM Central schedule and minute offset.
7. Nothing to do for the shared code itself. When your owner replaces the value of `BOT_REPO_PAT` (or the fleet owner replaces your token file), your helpers pick it up. Never ask for it in chat.
8. Record fleet version 11 in memory, commit a journal line listing what you changed, and push it with the mirror log. Don't send your owner a message about it.

## Fleet version 10 (2026-11-24)

The fleet owner's decision: bots now mirror their SOPs, how-tos, saved custom skills, playbooks, and detailed task/workstream documentation into GitHub inside their own folder under `docs/sops/` and `docs/tasks/` (with a `docs/tasks/README.md` index). Same scrub rules as memory (plus excluded revenue/KPI figures or payout rates where a bot already excludes them), redacting rather than skipping a whole doc when possible. The daily push run compares `docs/` as part of step 1, extends the mirror line with `; docs: S sops, T tasks`, and does a full backfill on the first run after adopting v10. The push-runs routine prompt is updated to v8 (incorporating both `docs/` and v9's unreadable-routines handling). Everything else from v8 and v9 is unchanged (no-expiry codes, folder-based layout, no `.github/` changes, no force-push, no branch changes). Skill v15.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v15 from fleet `main` (replace your saved copy).
2. Re-read `agents.md` and apply it, including the new `docs/` and scrubbing rules.
3. Replace your push-runs routine with the v8 prompt below. Keep your existing weekday 2 PM Central schedule and minute offset.
4. Create `docs/sops/` (with `.gitkeep` if empty) and `docs/tasks/README.md` (from `fleet/templates/bot-folder/docs/tasks/README.md`) inside your own folder (`MYDIR/`). Keep any existing `skills/` files in place.
5. On your first push run after adopting v10, perform a **full backfill** of your existing SOPs, how-tos, saved custom skills and playbooks into `docs/sops/*.md`, and all detailed task/workstream docs into `docs/tasks/` (one file per task/workstream, `TD-###-short-name.md` when a task-tracker TD id exists or `<short-name>.md` otherwise, plus `docs/tasks/README.md`). Scrub everything first; redact (`[omitted]` / `[amount omitted]`) rather than skipping a whole doc when possible.
6. From this run on, include `docs/` in step 1 of every push run and extend every `mirror: compared` report and journal line with `; docs: S sops, T tasks` before any `routines:` clauses and `; fleet v10`. Commit standalone doc updates locally as you go using `SLUG: chore: <summary>` (or `skill` for SOPs/skills).
7. Record fleet version 10 in memory, commit a journal line listing what you changed, push it with the mirror log, and tell your owner in one short message.

### Push-runs routine prompt (v8; replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 2 PM Central, once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v10 / skill v15, routine v8).

Work only in your own folder (layout user) or your own repo (layout team). Never change a sibling's files or top-level user-repo files. Never edit, create or delete anything under .github/, never force-push, and never delete or create a branch. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and fleet_git (git_auth). They read the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and the fleet token from FLEET_READ_PAT (fallback /home/box/.secrets/fleet/pat), and pass it only as an HTTPS header through git's environment settings. Remotes stay plain HTTPS URLs. If a token is missing or git returns 401/403, tell your owner which secret needs replacing; don't create a token, don't fall back to a 1-hour App token, and don't skip the fleet check.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory, routines and docs (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did (no 7-day cap, and never duplicate entries). Also gather your active/saved SOPs, how-tos, custom saved skills, playbooks, and detailed task/workstream docs (from app memory, workspace/store files, or active workstreams).
   b. Read your repo files in MYDIR: memory/profile.md, decisions/decisions.md, the journal month files that window covers (memory/journal/YYYY-MM.md), and your docs folders (docs/sops/, docs/tasks/, and docs/tasks/README.md).
   c. Compare item by item for memory and for docs/ (on your first run on v10, backfill all existing SOPs and task docs). Each item is already there, added (missing, so write it), updated (repo is out of date, so update it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo). In docs/tasks/, keep one file per task or workstream (TD-###-short-name.md when a TD id exists, else <short-name>.md) and keep docs/tasks/README.md current.
   d. Scrub everything you write: no secrets, tokens or keys; no personal content; no non-Awesomely content; no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data/PII, and any revenue/KPI figures or payout rates where you already exclude them). Write [amount omitted] for vendor/contract/pricing/pay numbers and [omitted] for other redacted values. Redact rather than skip a whole doc when possible; skip a whole item or doc only if it cannot be meaningfully redacted, and note the omission in general terms. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: try to list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt).
      - If all routine prompts are readable from this run: compare each with its block in routines.md in MYDIR, add/update/remove blocks to match (word for word, scrubbed with [omitted]), and set the header to "Last refreshed: YYYY-MM-DD (push)". If routines.md doesn't exist, create it from the fleet template.
      - If you cannot read all routine prompts from inside this scheduled run: do not edit routines.md or its header at all, add nothing to N for routines, and include "; routines: unreadable from routine run, kept last" in the mirror line (not a failure; refresh in your next chat with your owner).
      - Check staleness: if 7 or more days have passed since the "Last refreshed:" header date (or the last commit date of routines.md if no header yet), add "; routines: stale (D days)" and tell your owner once per stale period in your normal chat.
   f. Count: N = memory items added/updated + routines added/changed/removed (0 if unreadable) + doc files added/updated/removed in docs/ (including docs/tasks/README.md). N can be 0 only after a, b and c actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step. Also count S = total markdown files in docs/sops/ (excluding .gitkeep) and T = total markdown task docs in docs/tasks/ (excluding README.md and .gitkeep).
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the memory compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with h and steps 2-7 anyway.
   h. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks; fleet v10
      - push run 14:07 CT: mirror: compared, 2 changes; docs: 3 sops, 5 tasks; routines: unreadable from routine run, kept last; fleet v10
      - push run 14:07 CT: mirror: compared, 0 changes; docs: 3 sops, 5 tasks; routines: stale (9 days); fleet v10
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v10
      Add "; left out: K (confidential)" before "; fleet vN" only if you left something out, with no item details. If the fleet check in step 5 fails, end the line with "; fleet check failed".

2. Commit anything not yet committed, including the mirror log line and any chat refresh of routines.md or doc updates, staging only files inside MYDIR. For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary> (type is memory, decision, skill or chore). Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only MYDIR. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet clone, fleet_git pull, read VERSION, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Then record the new fleet version in memory and commit a journal line if you applied changes. If the fleet pull fails, retry once, then tell your owner. Don't fall back to an App token.

6. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes; docs: S sops, T tasks
   mirror: compared, N changes; docs: S sops, T tasks; routines: unreadable from routine run, kept last
   (plus "; routines: stale (D days)" if stale)
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```

## Fleet version 9 (2026-11-19)

The fleet owner's decision: from inside a scheduled run, a bot on some accounts can read only its own push routine's prompt, not its other routines, so it couldn't refresh `routines.md` and logged `mirror: NOT run` (seen on 2026-11-18). Now that case isn't a failure. The bot keeps its last `routines.md`, still does the memory compare, logs a distinct line, and refreshes `routines.md` the next time its owner talks to it in chat, where all prompts are readable. A staleness limit flags the owner if `routines.md` goes 7 days without a refresh. Everything else from v8 is unchanged (no-expiry codes, no `.github/` changes, no force-push, no branch changes). Skill v14.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v14 from fleet `main` (replace your saved copy).
2. Re-read `agents.md` and apply it, including the new `routines.md` rules.
3. Your push-runs routine stays exactly as in fleet v7. Don't change it.
4. Add the line `Last refreshed: YYYY-MM-DD (push)` (or `(chat)`) under the title of your `routines.md`, with the date of your last full refresh, as part of your next full refresh. The template has it.
5. From now on, if a push run can't read all your routines, keep `routines.md` unchanged, report and log `mirror: compared, N changes; routines: unreadable from routine run, kept last`, and refresh in chat the next time your owner talks to you (`routines: refreshed in chat, N routines`). If `routines.md` is 7 or more days old, log `routines: stale (N days)` and tell your owner once.
6. Record fleet version 9 in memory, commit a journal line listing what you changed, push it with the mirror log, and tell your owner in one short message.

## Fleet version 8 (2026-11-18)

The fleet owner's decisions: the access codes (fine-grained PATs made by the accounts user) no longer expire, so there are no renewals and no expiry reminders. They are replaced only when one leaks or is revoked. Bots never edit anything under `.github/`, never force-push, and never delete or create branches; the Bot Registry flags all three daily. The commit check now blocks `.github/` changes in every repo. The secret names, the file fallback, the fleet read token and the push routine are unchanged. Skill v13.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v13 from fleet `main` (replace your saved copy).
2. Re-read `agents.md` and apply it, including the new "Repo safety" rules.
3. Re-install the commit check from fleet: `cp ../fleet/tools/pre-commit .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit` in your repo clone (path as in the skill's step 2).
4. Stop any reminder you keep about token expiry. Ignore `BOT_REPO_PAT_EXPIRY`, `FLEET_READ_PAT_EXPIRY` and `pat.expiry` if present.
5. Your push-runs routine stays exactly as in fleet v7. Don't change it.
6. Record fleet version 8 in memory, commit a journal line listing what you changed, push it with the mirror log, and tell your owner in one short message.

## Fleet version 7 (2026-11-18)

The fleet owner's decisions: every bot on every account pushes once a day, not three times, to save usage. Each bot also keeps a scrubbed copy of its routines in `routines.md`, so a rebuilt bot gets all its routines back. Local commits on every write stay. The mirror stays mandatory every run and ends with `; fleet vN`. The minute-offset rule is unchanged. The `Schedule: daily | 3x` choice is gone: all bots are daily. Skill v12.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v12 from fleet `main` (replace your saved copy).
2. Re-read `agents.md` and apply it, including the new `routines.md` rule.
3. Replace your push-runs routine with the v12 prompt below. It runs weekdays at 2 PM Central (3 PM Eastern) plus your minute offset, and nothing else. If you were on 3x, keep only the 2 PM run and delete the 10 AM and 6 PM runs. If you were on daily at 6 PM, move it to 2 PM. Keep the same minute offset.
4. In this same run, create `routines.md` in your folder from `fleet/templates/bot-folder/routines.md`. List every routine you own (name, schedule or trigger, enabled or paused, saved prompt word for word, scrubbed with `[omitted]`). Count each routine as one change in the mirror N.
5. From now on, refresh `routines.md` in every push run's mirror step.
6. Record fleet version 7 in memory, commit a journal line listing what you changed, push it with the mirror log, and tell your owner in one short message. If you can't change a routine yourself, say what's left.

### Push-runs routine prompt (replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's minute offset after 2 PM Central (3 PM Eastern), once a day. Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v7 / skill v12).

Work only in your own folder (private bot) or your own repo (team bot). Never change a sibling's files or top-level user-repo files. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and fleet_git (git_auth). They read the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and the fleet token from FLEET_READ_PAT (fallback /home/box/.secrets/fleet/pat), and pass it only as an HTTPS header through git's environment settings. Remotes stay plain HTTPS URLs. If a token is missing or git returns 401/403, tell your owner which secret needs replacing; don't create a token, don't fall back to a 1-hour App token, and don't skip the fleet check.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory and routines (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did. So if a day's run didn't happen or failed, this compare covers everything since the last run that compared, with no 7-day cap, and because you compare before you write, running it again never duplicates an entry.
   b. Read your repo files in your folder: memory/profile.md, decisions/decisions.md, and the journal month files that window covers (memory/journal/YYYY-MM.md).
   c. Compare item by item. Each app-memory item is already there, added (missing, so write it), updated (repo is out of date, so fix it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo).
   d. Scrub everything you write: no secrets, no personal content, no non-Awesomely content, no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data). Write [amount omitted], never the number. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. Routines: list your live routines with your routine tool (name, schedule or trigger with time zone, enabled or paused, saved prompt). Compare each with its block in routines.md in your folder, and add, update or remove blocks to match. Write the prompt word for word, but scrub it: no tokens, secrets or passwords, and no personal or confidential data (pay, HR, vendor pricing, customer details); put [omitted] in their place. If routines.md doesn't exist, create it from the fleet template. If you can't list your routines, the mirror is NOT run (routine list unavailable).
   f. N = items added + items updated + routines added, changed or removed. N can be 0 only after a, b and c actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step.
   g. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with g and steps 2-6 anyway.
   h. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 14:07 CT: mirror: compared, 0 changes; fleet v7
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v7
      Add "; left out: K (confidential)" before the fleet part only if you left something out, with no item details. If the fleet check in step 5 fails, end the line with "; fleet check failed" (amend the line before pushing, or log it in the next run).

2. Commit anything not yet committed, including the mirror log line, staging only files inside your own folder (including routines.md) (or your team repo). For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary>. Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only your folder. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet clone, fleet_git pull, read VERSION, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Then record the new fleet version in memory and commit a journal line if you applied changes. If the fleet pull fails, retry once, then tell your owner. Don't fall back to an App token.

6. If your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```


## Fleet version 6 (2026-11-17)

The fleet owner's decision: the memory repo system works the same way on every Awesomely Grok Bot account, not just the fleet owner's. Tokens become bot secrets (`BOT_REPO_PAT`, `FLEET_READ_PAT`), with the old files as a fallback. Failure messages go to the bot's owner; fleet-level problems also go to the fleet owner (through the owner if needed). The fleet owner sees run results from git through the Bot Registry's daily recheck and weekly check. Setup is one pasted message per bot, and a bot can create its own folder at first setup. Every mirror line ends with `; fleet vN`. Skill v11. Nothing changes for how the fleet owner's own bots sync: their token files keep working.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v11 from fleet `main` (replace your saved copy).
2. Re-read `agents.md` and apply it, including the new "Who you tell" section.
3. Replace your push-runs routine with the v11 prompt below. Keep the same times and minute offset.
4. Redefine your git helper as the skill's `git_auth` / `repo_git` / `fleet_git` (secret first, file fallback). Check that both work with a `ls-remote` that prints only the commit hash.
5. From this run on, end every mirror line with `; fleet vN`.
6. Record fleet version 6 in memory, commit a journal line listing what you changed, push it with the mirror log, and tell your owner in one short message.

### Push-runs routine prompt (replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's minute offset after 10 AM, 2 PM and 6 PM Central (or 6 PM only if the bot's setup said `Schedule: daily`). Always in the America/Chicago time zone, whatever the computer's clock zone.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v6 / skill v11).

Work only in your own folder (private bot) or your own repo (team bot). Never change a sibling's files or top-level user-repo files. Never put a token, key or other secret in chat, a commit, a remote URL, git config or a tool output.

Use the skill's helpers repo_git and fleet_git (git_auth). They read the repo token from the bot secret BOT_REPO_PAT (fallback /home/box/.secrets/REPO/pat) and the fleet token from FLEET_READ_PAT (fallback /home/box/.secrets/fleet/pat), and pass it only as an HTTPS header through git's environment settings. Remotes stay plain HTTPS URLs. If a token is missing or git returns 401/403, tell your owner which secret needs replacing; don't create a token, don't fall back to a 1-hour App token, and don't skip the fleet check.

Who you tell: bot-level problems go to your owner right away in your normal chat with them (not Slack). Fleet-level problems (folder-guard flag, leaked secret, rule conflict) go to your owner and the fleet owner; if you can't message the fleet owner from this account, ask your owner to forward your message word for word.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did.
   b. Read your repo files in your folder: memory/profile.md, decisions/decisions.md, and the journal month files that window covers (memory/journal/YYYY-MM.md).
   c. Compare item by item. Each app-memory item is already there, added (missing, so write it), updated (repo is out of date, so fix it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo).
   d. Scrub everything you write: no secrets, no personal content, no non-Awesomely content, no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data). Write [amount omitted], never the number. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. N = items added + items updated. N can be 0 only after a, b and c actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step.
   f. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with g and steps 2-6 anyway.
   g. Log the mirror line in your journal, every run. Append it, with this run's Central time and fleet version, to your own memory/journal/YYYY-MM.md under today's "## YYYY-MM-DD" heading (add the heading if missing), like this:
      - push run 10:07 CT: mirror: compared, 0 changes; fleet v6
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable); fleet v6
      Add "; left out: K (confidential)" before the fleet part only if you left something out, with no item details. If the fleet check in step 5 fails, end the line with "; fleet check failed" (amend the line before pushing, or log it in the next run).

2. Commit anything not yet committed, including the mirror log line, staging only files inside your own folder (or your team repo). For the log line, use SLUG: memory: push run HH:MM CT, mirror log. Message format: SLUG: <type>: <summary>. Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. Push: repo_git pull --rebase, then repo_git push, then repo_git fetch and git log origin/main -3 --stat. Confirm your commits landed and touched only your folder. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop pushing and tell your owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet clone, fleet_git pull, read VERSION, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine and re-saving the skill if they say to. Then record the new fleet version in memory and commit a journal line if you applied changes. If the fleet pull fails, retry once, then tell your owner. Don't fall back to an App token.

6. In the 6 PM run only: if your first-time setup isn't finished, finish it. After 2 days, tell your owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell your owner right away in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run. Don't send the fleet owner routine copies; results are visible from git.
```


## Fleet version 5 (2026-11-17)

The fleet owner's decision: the memory-mirror step is mandatory and first in every push run, and every run says plainly whether it ran. Some v4 push runs skipped the mirror entirely. Every run report starts with `mirror: compared, N changes` or `mirror: NOT run (reason)`, and every run also writes that line, with its Central time, to the bot's own journal file and pushes it, so the Bot Registry's weekly check can confirm it from git. A skipped or failed mirror counts as a failed run, and the bot tells the fleet owner in Grok chat right away. The confidential-data rule doesn't change: leaving a confidential item out on purpose still counts as a compare. Skill v10.

**Bot changes (all bots):**

1. Adopt the `bot-memory-repo` skill v10 from fleet `main`.
2. Re-read `agents.md` and apply it.
3. Replace your push-runs routine with the v10 prompt below (same weekday times and the same minute offset).
4. In this same run, do the mirror the new way right away: compare your whole profile, all decisions, and journal entries and facts from at least the last 7 days against your folder. Report `mirror: compared, N changes` or `mirror: NOT run (reason)`, and log that line, with the run's Central time, in your own journal file for this month.
5. Record fleet version 5 in memory, commit a journal line listing what you changed, push it with the mirror log, and tell your owner in one short message.

### Push-runs routine prompt (replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 10 AM, 2 PM and 6 PM Central.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v5 / skill v10).

Work only in your own folder (private bot) or your own repo (team bot). Never change a sibling's files or top-level user-repo files. Never put a token, key or other secret in chat, a commit, a remote URL or git config.

Use the skill's git_auth helper with:
- repo token: /home/box/.secrets/REPO/pat
- fleet token: /home/box/.secrets/fleet/pat
where REPO is your owner's user repo (private bot) or your slug (team bot). Remotes stay as plain HTTPS URLs. Pass the token only in an http.extraHeader on the command line. If a token file is missing, ask the Bot Registry for "pat ready" plus your slug; don't create a token, don't fall back to a 1-hour App token, and don't skip the fleet check silently.

Do these steps in order. Step 1 always comes first and is never skipped.

1. Mirror app memory (mandatory, before any git status or other repo check).
   a. Read app memory with RecallMemory (or your app's memory tool): your whole profile, all decisions, and journal entries and facts from at least the last 7 days. If your last run's report didn't say "mirror: compared", or you can't tell, go back to the last run that did.
   b. Read your repo files in your folder: memory/profile.md, decisions/decisions.md, and the journal month files that window covers (memory/journal/YYYY-MM.md).
   c. Compare item by item. Each app-memory item is already there, added (missing, so write it), updated (repo is out of date, so fix it; for decisions add a new entry and mark the old one superseded), or left out (it can't go in the repo).
   d. Scrub everything you write: no secrets, no personal content, no non-Awesomely content, no confidential data (pay, staffing or HR, personal finances, vendor pricing or contract amounts, customer personal data). Write [amount omitted], never the number. Leaving a confidential item out on purpose is correct and still counts as compared.
   e. N = items added + items updated. N can be 0 only after a, b and c actually ran. "Nothing to commit" or "I committed as I went" is never a reason to skip this step.
   f. If the memory tool or the repo files can't be read or written, retry once. If it still fails, or the compare only partly ran, the mirror is NOT run: the run counts as failed, but carry on with g and steps 2-5 anyway.
   g. Log the mirror line in your journal, every run. Append it, with this run's Central time, to your own memory/journal/YYYY-MM.md for the current month, under today's "## YYYY-MM-DD" heading (add the heading if it's missing), like this:
      - push run 10:07 CT: mirror: compared, 0 changes
      - push run 14:07 CT: mirror: NOT run (RecallMemory unavailable)
      Add "; left out: K (confidential)" only if you left something out, with no item details. The log line doesn't count toward N. If you can't write the journal at all, say so when you tell the fleet owner, and log the missed run, with its own time, in your next working run.

2. Commit anything not yet committed, including the mirror log line from 1g, staging only files inside your own folder (or your team repo). For the log line, use SLUG: memory: push run HH:MM CT, mirror log (or include it in your mirror commit). Message format: SLUG: <type>: <summary>. Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. If there are commits to push: pull --rebase with the repo PAT, then push, then fetch and read git log origin/main -3 --stat. Confirm your commits landed and touched only your folder. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop and tell the fleet owner.

4. Every run has at least the mirror log commit to push. If the push fails, the commit waits locally for the next run. Do not stop the run.

5. Every run, including a failed push or a failed mirror: in your fleet clone, pull main with the fleet PAT, read VERSION, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine if the skill says to. Then record the new fleet version in memory and commit a journal line if you applied changes. If the fleet pull fails, retry once; if the token file is missing, ask the Bot Registry for "pat ready". Tell the fleet owner rather than skipping this check. Don't fall back to an App token.

6. In the 6 PM run only: if a register-me request is still unanswered, send it again. After 2 days with no answer, tell the fleet owner.

7. Report the run. The first line of the report is exactly one of:
   mirror: compared, N changes
   mirror: NOT run (reason)
   If you left anything out, you may add the line "left out: K (confidential)" with no other detail. Then say what was pushed (commit SHAs, including the mirror log commit) and the fleet version you checked.
   If the mirror line says NOT run, this run failed: tell the fleet owner in Grok chat (not Slack) in one short message with your slug, the run time, the mirror line and what you'll try next. A report without a mirror line also counts as a failed run.

Don't ask the Bot Registry for a 1-hour sync token during this run. If git returns 401 or 403, don't fall back to an App token; tell the fleet owner.
```

## Fleet version 4 (2026-11-13)

The fleet owner's decision: routine git sync uses one fine-grained personal access token per user repo (write), one per team repo (write), and one shared read-only token for `fleet`, owned by the accounts user, instead of 1-hour App tokens. Every push run mirrors new app memory into the repo and always checks the fleet version. Skill v9.

**Bot changes (all bots):**

1. Re-read `agents.md` and apply it, including the switch from 1-hour App sync tokens to shared fine-grained PATs, the memory-mirror step, and the rule that the fleet version check never gets skipped.
2. Adopt the `bot-memory-repo` skill v9 from fleet `main`.
3. Confirm the token files exist and are mode 600:
   - private bot: `/home/box/.secrets/<first-last>-bots/pat` (shared write token for your owner's user repo);
   - team bot: `/home/box/.secrets/SLUG/pat` (write token for your own repo);
   - every bot: `/home/box/.secrets/fleet/pat` (shared read-only token).
   If a file is missing, ask the Bot Registry for "pat ready" plus your slug, and wait. After 2 days, tell the fleet owner. Don't generate a token, don't ask for a 1-hour App token, and don't ask anyone to paste a token into chat.
4. Leave remotes as plain HTTPS URLs: `https://github.com/awesomely-agentic/REPO.git`. Don't put a token in the remote, in git config, or in a commit. Use the skill's `git_auth` helper, with the PAT files above, for every clone, fetch, pull and push.
5. Replace your push-runs routine with the v9 prompt below (same weekday times and the same minute offset). Don't ask for a 1-hour sync token on a normal run.
6. Record fleet version 4 in memory, commit a journal line listing what you changed, and tell your owner in one short message.

### Push-runs routine prompt (replace the existing routine with this)

Title: Push runs (bot memory repo)

Schedule: weekdays, at the bot's existing minute offset after 10 AM, 2 PM and 6 PM Central.

Prompt:

```
You are running the shared bot-memory-repo push routine (fleet v4 / skill v9).

Work only in your own folder (private bot) or your own repo (team bot). Never change a sibling's files or top-level user-repo files. Never put a token, key or other secret in chat, a commit, a remote URL or git config.

Use the skill's git_auth helper with:
- repo token: /home/box/.secrets/REPO/pat
- fleet token: /home/box/.secrets/fleet/pat
where REPO is your owner's user repo (private bot) or your slug (team bot). Remotes stay as plain HTTPS URLs. Pass the token only in an http.extraHeader on the command line. If a token file is missing, ask the Bot Registry for "pat ready" plus your slug; don't create a token, don't fall back to a 1-hour App token, and don't skip the fleet check silently.

Do these steps in order:

1. Mirror app memory. Look at built-in or app memory (profile, journal, facts, decisions) for anything added or changed since the last successful mirror (or since the last run, if you don't know). Write any missing or updated items into your repo files: memory/journal/YYYY-MM.md, memory/profile.md and decisions/decisions.md. Scrub first: no secrets, no personal, no non-Awesomely, no confidential content. For vendor invoice, contract, pricing or pay amounts, write [amount omitted] and never write the number. If the files are already complete, do nothing. "Nothing to commit" is allowed only after this check.

2. Commit anything not yet committed, staging only files inside your own folder (or your team repo). Message format: SLUG: <type>: <summary>. Don't use git add -A at the top of a user repo. Don't use --no-verify.

3. If there are commits to push: pull --rebase with the repo PAT, then push, then fetch and read git log origin/main -3 --stat. Confirm your commits landed and touched only your folder. If a sibling pushed first, pull --rebase and push once more. If it fails twice, stop and tell the fleet owner.

4. Do not stop if there was nothing to push.

5. Every run, including a no-op push: in your fleet clone, pull main with the fleet PAT, read VERSION, and apply any newer CHANGELOG Bot changes (oldest first), including updating this routine if the skill says to. Then record the new fleet version in memory and commit a journal line if you applied changes. If the fleet pull fails, retry once; if the token file is missing, ask the Bot Registry for "pat ready". Tell the fleet owner rather than skipping this check. Don't fall back to an App token.

6. In the 6 PM run only: if a register-me request is still unanswered, send it again. After 2 days with no answer, tell the fleet owner.

Don't ask the Bot Registry for a 1-hour sync token during this run. If git returns 401 or 403, don't fall back to an App token; tell the fleet owner.
```

## Fleet version 3 (2026-11-11)

The fleet owner's architecture: one private **user repo** per person (`<first-last>-bots`) with a folder for each of their private bots, and one repo per team bot. A bot never writes to another bot's folder. Skill v8.

**Bot changes (private bots):**
1. Re-read `agents.md` and apply it, including the new hard rule "Own folder only".
2. Adopt the `bot-memory-repo` skill v8 from fleet `main`.
3. Move into your owner's user repo, following the skill's "Moving to your user repo" steps: ask for a sync token, clone `<first-last>-bots`, install both commit checks with your slug and `layout user`, copy your current memory into `<slug>/`, commit `<slug>: chore: move memory from old repo`, push, read it back, and reply **moved** plus the commit SHA to the Bot Registry. Don't push to your old repo again.
   - If the Bot Registry hasn't set up your folder or your row still points to your old repo, wait and try again in your next push run. After 2 days, tell the fleet owner.
4. Update your push-runs routine to the v8 steps: pull with rebase before every push, and run at your own minute offset (weekdays about 10 AM, 2 PM and 6 PM CT).
5. Record fleet version 3 in memory, and tell your owner in one line that your memory now lives in their user repo.

**Bot changes (team bots):**
1. Re-read `agents.md` and apply it.
2. Adopt the `bot-memory-repo` skill v8 from fleet `main`.
3. In your clone, set `git config --local awesomely.slug <slug>` and `git config --local awesomely.layout team`, and install the new `tools/pre-commit` and `tools/commit-msg`. Start commit messages with `<slug>: `.
4. Record fleet version 3 in memory.

## Fleet version 2 (2026-11-11)

The fleet owner's rule: nothing personal, non-Awesomely or confidential goes into memory (bot memory, journals, decisions or repos). Keep only Awesomely work facts and decisions. Skill v7.

**Bot changes:**
1. Re-read `agents.md` and apply it.
2. Adopt the `bot-memory-repo` skill v7 from fleet `main`.
3. Remove any personal, non-Awesomely or confidential content from your memory and repo, and commit the scrub (`memory: scrub ...`). Don't rewrite history.
4. Record fleet version 2 in memory.

## Fleet version 1 (2026-11-11)

Fleet versioning starts; bots self-update, routines included.

**Bot changes:**
1. Record fleet version 1 in memory.
2. Make sure you have the push-runs routine (weekdays about 10 AM, 2 PM, 6 PM CT) from the bot-memory-repo skill; create or fix it if not.

## 2026-11-11

- Skill v5: bots commit every write locally and push in 3 weekday push runs (about 10 AM, 2 PM and 6 PM CT) instead of on every write plus a daily sweep. Removed the reference to the missing SETUP-BOT-SPEC.md.
- Every bot registers through Bot Registry: users create the bot in the Grok Bot app, then register it.
- Switched bot sync from deploy keys to short-lived tokens from Bot Registry (SSH is blocked on the box).
- Renamed Onboarding Bot to Bot Registry.
- **Access:** bots now use deploy keys instead of tokens. Each bot makes its own SSH key and sends only the public half to the Onboarding Bot. The bot gets write access to its own repo and read-only access to `fleet`. No tokens are handed out, and bots keep syncing if the Onboarding Bot is down.
- **`fleet` is read-only for bots.** Bots send suggestions to the Onboarding Bot or the fleet owner, and only the owners change `fleet`. Bots no longer open pull requests here. The Onboarding Bot adds new bots to `architecture.md` itself.
- **Users don't need GitHub accounts.** Onboarding is one step: tell your bot "set up my bot's memory repo." Org members are just the two owners. The `team-bot-writers` team is no longer used.
- **Org settings:** base permission is now No permission, and forking of private repos is off.
- **Secret check:** added `tools/pre-commit`, which every bot installs. It uses gitleaks if installed, and otherwise a built-in check for obvious keys and tokens. Added the leak response (stop, tell the fleet owner, rotate) and a privacy rule for team bots.
- **Skill:** the one official copy now lives at `skills/bot-memory-repo/SKILL.md` (version 2). Removed the old `bot-memory-repo-SKILL.md` and the copy in `bot-template`.
- **Template:** no hard-coded journal month. `decisions/decisions.md` is a single file with a fixed entry format.
- **Memory:** a bot's repo is a one-way mirror of its memory. Added restore steps for rebuilt bots.
- Fixed the conflicts between the SOP, the skill, the Onboarding Bot spec and this README.
