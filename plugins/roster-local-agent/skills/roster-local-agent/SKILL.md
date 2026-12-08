---
name: roster-local-agent
description: Talk to Roster bots from this terminal with the `roster` CLI, as the person who issued its agent token. Use when the user asks you to ask, ping, message, brief or hand work to a Roster bot (such as Reel, Helm, Wright, Jimmy), to wait for a bot's reply, to read or continue a Roster thread, to list Roster bots or threads, or to manage Roster from the terminal (bot settings, workspaces, members, projects, hosts, secrets, routines, flows and more) with a Manage token. Never call the Roster API with curl or another HTTP client.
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

## Manage Roster (only with a Manage token)

If the person ticked **Manage** when they issued the token (decision 0069), you may change what they may change in the web app, through the web app's own routes and checks. The audit log names the agent. `roster whoami` shows whether the token may manage. Without Manage these commands fail with `agent-scope` and exit 5: tell the person to issue a token with Manage under **Me → Local agents**. Do not look for another way in.

Run `roster help` for the full list. The main ones:

```sh
roster bots show reel;  roster bots configure reel --model opus --effort high --max-parallel-runs 2
roster bots instructions reel --file instructions.md;  roster bots mcp reel set linear --transport http --url https://mcp.linear.app/mcp
roster bots create --workspace fsai --name Ledger --engine claude --host fsai-vps;  roster bots archive ledger
roster bots access reel grant max@fsai.test configure
roster bots host-control|folders|services|stacks|github|memory|dreams|adopt reel …
roster workspaces …;  roster members fsai …;  roster groups fsai …;  roster departments fsai …;  roster projects fsai …
roster hosts …;  roster hosts github-apps fsai-vps add <name> --app-id N --key-file F
roster secrets fsai-vps;  roster secrets fsai-vps set fsai reel NAME < value-file    # names only; the value from stdin or --file
roster routines reel …;  roster triggers reel …;  roster links …;  roster responsibilities fsai …
roster connections fsai …;  roster spend --workspace fsai;  roster spend limit bot reel 20
roster flow list|create|draft|publish|state|start|runs|step|flag|cancel … --workspace fsai
roster threads rename|share|archive|model|goal <id> …;  roster work-items fsai …
```

- Change only what the person asked for. Show them a command that changes more than one thing, or removes something, before you run it.
- **Secret values.** The CLI seals a secret and a GitHub App key to the host key on this machine. Give the value on stdin or with `--file`, never as an argument, and never print, echo or log it. Never ask the person to paste a secret value into the chat. Roster never returns a value, so there is nothing to read back.
- Some things stay in the web app, and the CLI refuses them: answering or approving cards, deciding a bot's proposal or a review, issuing or revoking agent tokens, and anything that hands out a credential (a new host's token, a desk token, a new trigger's address). Tell the person to do these in the web app.
- `roster connections fsai connect <toolkit>` prints an address where the person signs in. Give them the address; you do not sign in.

## Hard rules

- **Only the `roster` CLI.** Never call the Roster API with `curl`, `fetch`, `wget`, Python or any HTTP client. Never send the `X-Roster-UI` or `Tailscale-User-Login` headers. If `roster` fails, report the error to the person; do not work around it.
- **Never print, copy or move the agent token.** Do not read `~/.config/roster/agent.json`, do not echo `ROSTER_AGENT_TOKEN`.
- **Cards are for people.** A card waits for the person's decision; you tell them, you do not decide. A Manage token does not change this.
- **No secret values.** Never read, print, copy or put in an argument a secret value, a host token or a GitHub App key. Secrets go to Roster only sealed, through `roster secrets … set` with stdin or `--file`.
- **One ask per question.** On exit 3, wait and read the thread; asking again starts duplicate work for the bot.
- **Private by default.** `roster ask` starts a private thread for the person. If others should see it, the person shares it in the web app.
- `roster-send` is the old script. Use `roster ask` instead, even if `roster-send` is still on the machine.
