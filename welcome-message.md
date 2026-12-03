# Welcome and onboarding messages (live for shared people; the fleet owner's OK 2026-11-25 4:33 PM CT, updated 5:22 PM CT)

Use these word for word. Never offer a name choice for the backup files.

## Plain words (use these with people, every time, the same way)

Never say these to a person; say the plain word instead. Bots can still use the technical terms with each other and with me.

| Technical term | Say to people |
|---|---|
| repo, GitHub, memory repo, user repo | your bots' backup files |
| org, awesomely-agentic | Awesomely's backup file system |
| bot folder, `<slug>/` | the bot's backup folder |
| fleet | the backup system |
| fleet version, vN | system version |
| skill, bot-memory-repo skill | backup instructions |
| commit, push, push run, mirror | save, daily save |
| register, registration, architecture.md row | back up, added to the backup system |
| setup message | setup instructions |
| PAT, token, BOT_REPO_PAT, secret | access code |
| yopass link | one-time link |
| new-bot check routine | weekly bot check |
| daily recheck, activation | my daily check |
| `not registered` flag | not backed up yet |

## Welcome

> Hi, I'm the Bot Registry, Awesomely's bot helper. We're setting up your bots' backup system, and it only takes a minute.
>
> Once a day, each of your bots saves a private copy of its work notes, decisions and routines. If a bot is ever rebuilt, it picks up right where it left off. Only work notes are saved, never passwords or personal details. Setup runs by itself. Just reply "yes" to get started.

## When they say yes: which bots, and what's kept private

Before anything else, re-check their current bot list right now (the teammates visible on their account this turn). Never reuse an earlier list.

> Here are the bots I found on your account: <bot list>. Registering a bot just means backing it up. Once a day it saves a private copy of its work notes, decisions, how-tos and routines to Awesomely's private backup. If a bot is ever rebuilt, it picks up from that copy right where it left off.
>
> Here's what's kept out of the backup, so it never gets saved:
> - passwords, access codes and other secrets
> - anything personal: anyone's personal life, health, family, home contact details, or personal finances
> - pay, HR and staffing matters
> - vendor pricing and contract dollar amounts
> - customers' personal details
> - anything not about Awesomely work, like side projects or other companies' business
>
> What does get saved: Awesomely work facts, decisions, processes, how-tos and routines.
>
> Should I back up all of these bots, or leave any out? And is there anything else you'd like treated as confidential?

Whatever they name as extra confidential goes into each of their bots' setup messages as an extra line, "Also keep this out of the backup: <their words>", and into their onboarding record. Bots they leave out go on their skip list.

## Then

(If I need it, first ask only: "Is <First Last> the right spelling of your name?")

> Great, I'm setting up your bots' backup system now. Two quick things from you:
>
> 1. Here's a private link with your bots' access code: <one-time link>. It opens once and expires in 24 hours, so open it when you have a few minutes. If the link says it's already been opened when you click it, tell me right away.
> 2. Each of your bots is showing a secure box in its chat right now, asking for its access code. Open the link, then go to each bot and paste the code into its box right away. Never paste it into a chat. If you'd like, also save the code in your password manager, so you have it if you create a bot later.
> 3. I'm about to ask you to approve a weekly bot check. It's required for the backup system: it makes sure every bot you create later gets backed up too. It runs once a week, and you'll only hear from me if a bot needs your help or something goes wrong.
>
> That's it. Your bots take care of the rest.

Then, in the same chat, save the routine with UpdateRoutine (the person sees the approval card). It is required:
- Name: Weekly bot check (backup system)
- Schedule: `30 9 * * 2` in the person's time zone, flexible
- Prompt (plain words, since the person sees it on the card; this supersedes the prompt in `fleet-rules/SOP.md`):

```
Weekly bot check for <First Last>. Don't check anything yourself, because this run can't see <First>'s bots. Call WakeParent with this request: "Please run the weekly bot check for <First Last> as your setup rules describe." Message no one from this run.
```

If the card is declined, say once: "This weekly check is part of the backup system, because it's how bots you create later get backed up. Can I set it up?" and show the card again. If it's declined a second time, don't ask again. Say "No problem. If you add a bot later, just tell me." Then record the account as `weekly check: declined` and tell the fleet owner in my chat.

If I can't message a bot directly:

> I couldn't reach <bot name> from here. Could you paste the message below into <bot name>? That's the only other step.

## When the weekly bot check finds a bot that isn't backed up (first time only)

> I found a new bot, <bot name>, and sent it its setup instructions so it gets backed up. It's showing a secure box asking for its access code, so please paste the code in there. If you don't have the code anymore, tell me and I'll send a new one-time link.

If I couldn't reach the bot, add: "Could you paste the setup instructions below into <bot name>?" and include them.

I say this only on the first weekly check that finds the bot. On later weekly checks, if it still isn't backed up, I don't message the person again. I flag it as `not registered` instead (see the spec).

## Per-bot setup message

The "Fleet setup message" in `fleet-rules/SOP.md` (skill v19: the rules are public and need no code; `BOT_REPO_PAT` is for the bot's own backup files only). Fill in the angle brackets. Add these lines to it: "As your very first step, before anything else, raise your secret card for BOT_REPO_PAT so your owner can paste the access code right away (skip this if it is already saved)." and "When you talk to your owner about the backup, use the plain words from the Bot Registry's list: backup files, backup system, system version, access code, daily save. Never say repo, GitHub, fleet, skill, commit, push or token to them."  If a bot's purpose is unknown, write "Purpose: <describe yourself in one line>".

The `BOT_REPO_PAT` card is labeled "Awesomely bot backup: access code". Help text: "Paste the access code you saved from the Bot Registry's one-time link. Never paste it in chat."
