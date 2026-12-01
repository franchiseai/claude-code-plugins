---
name: roster-local-agent
description: Talk to Roster bots from this terminal with the `roster` CLI, as the person who issued its agent token. Use when the user asks you to ask, ping, message, brief or hand work to a Roster bot (such as Reel, Helm, Wright, Jimmy), to wait for a bot's reply, to read or continue a Roster thread, or to list Roster bots or threads. Never call the Roster API with curl or another HTTP client.
---

# Talk to Roster bots (local agent)

Roster runs FSAI's AI bots. From this terminal you act in Roster **as the person**, through their **agent token**, with the `roster` CLI. Every action you take shows in Roster's audit log as "<person>, through local agent <name> on host <host>". Decision 0054 in the Roster repo has the rules; the person's guide is `docs/local-agents.md` there.

## Check that it works

```sh
roster whoami
```

- Exit 0: it prints who you act as and which workspaces the token reaches. Go on.
- Exit 5, `no agent token`: the person has not set it up. Tell them to issue a token in Roster under **Me → Local agents** and run `roster login --url <roster url>` themselves. Do not ask them to paste the token to you, and never write it into a file, a command or the chat.
- `command not found: roster`: tell the person to install it (the command is in `docs/local-agents.md`, and in the web app after they issue a token). Do not download or install it yourself unless they ask.

## Ask a bot and wait for the reply

```sh
roster bots                                   # which bots you may talk to (workspace/slug)
roster ask reel "ping" --wait 120             # new private thread; wait up to 120 s
roster ask reel - --title "Release notes" --wait 300 < brief.md   # a long message from a file or stdin
roster ask --thread <thread id> "Follow-up question" --wait 120  # continue the same thread
```

- Pick `--wait` to fit the work: 60 to 120 s for a quick question, up to 600 s for a task. Keep it under your own command timeout (Claude Code's Bash default is 120 s; pass a longer `timeout` on the Bash call for a longer wait).
- Use `--json` when you need to read the result in a program: `{ outcome, threadId, threadUrl, messageId, runId, runState, replies[], cards[], error }`.
- The thread id and its link are on stderr. Keep the thread id: use `--thread` for follow-ups, so the bot keeps the context.
- Slug clashes across workspaces: add `--workspace <slug>`.

## Read the exit code, then act

| Exit | Meaning | What you do |
|---|---|---|
| 0 | `replied` (or `sent` without `--wait`) | Use the reply on stdout. |
| 3 | `still-running` | The bot works on. Do **not** ask again. Check later with `roster thread <id> --since <message id>` (the command is in the output). |
| 4 | `needs-person` | The bot asked an approval card, or a usage limit holds the message. Tell the person the card's title and the link from the output, and stop. **Never approve, reject or answer a card yourself**, and never try to. |
| 1 | `failed` | Report the error from the output to the person. Ask before you retry. |
| 5 | credential | The token is missing, revoked, expired or not this person's. Tell the person to issue a new one. Do not look for another way in. |
| 2 | usage | Fix the command (`roster help`). |

## Read threads

```sh
roster thread <id>                       # the whole thread, runs that are still open, open cards
roster thread <id> --since <message id>  # only what came after a message
roster threads --bot reel --mine         # your recent threads with a bot
```

## Hard rules

- **Only the `roster` CLI.** Never call the Roster API with `curl`, `fetch`, `wget`, Python or any HTTP client. Never send the `X-Roster-UI` or `Tailscale-User-Login` headers. If `roster` fails, report the error to the person; do not work around it.
- **Never print, copy or move the agent token.** Do not read `~/.config/roster/agent.json`, do not echo `ROSTER_AGENT_TOKEN`.
- **Cards are for people.** A card waits for the person's decision; you tell them, you do not decide.
- **One ask per question.** On exit 3, wait and read the thread; asking again starts duplicate work for the bot.
- **Private by default.** `roster ask` starts a private thread for the person. If others should see it, the person shares it in the web app.
- `roster-send` is the old script. Use `roster ask` instead, even if `roster-send` is still on the machine.
