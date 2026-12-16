# Text from Claude Code, Codex or any AI agent

A skill and plugin that let your agent text you, or a contact, and read the reply over iMessage, RCS and SMS. It runs on Linux, Docker, Windows or any cloud, with no Mac. Texts go through [Claw Messenger](https://www.clawmessenger.com), from $5 a month.

## Install

Claude Code plugin, with the MCP server and the skill:

```bash
export CLAW_MESSENGER_API_KEY=cm_live_YOUR_KEY
claude plugin marketplace add tin-computer/imessage-with-no-mac
claude plugin install claw-messenger@claw-messenger
```

Codex:

```bash
codex mcp add claw-messenger --env CLAW_MESSENGER_API_KEY=cm_live_YOUR_KEY -- npx -y @emotion-machine/claw-messenger-mcp
npx skills add tin-computer/imessage-with-no-mac --full-depth --skill text-the-user
```

Get the key at [clawmessenger.com](https://www.clawmessenger.com/sign-up). The 7-day trial needs a card.

## Try it

Ask your agent:

> Run the tests, then text +15551234567 the result and wait for my answer before you push.

The agent registers the number, sends one text, and continues when your reply arrives.

To get these texts without asking each time, save this line with your number in `CLAUDE.md` or `AGENTS.md`:

```text
Text me at +15551234567 with the claw-messenger tools when a job takes more than a minute or two, or when you need an answer from me to go on.
```

## Codex without someone at the keyboard

In a normal session Codex asks you before it uses these tools. In `codex exec` there is nobody to ask, so the calls are refused. To allow unattended runs to register numbers and send texts, add one line to the server's block in `~/.codex/config.toml`:

```toml
[mcp_servers.claw-messenger]
default_tools_approval_mode = "approve"
```

Keep the `command`, `args` and `env` lines that `codex mcp add` wrote there.

## What is here

| Path | What it is |
| --- | --- |
| `SKILL.md` | Setup for each agent and framework, plans and limits |
| `skills/text-the-user/` | The job skill: text someone, wait, report the answer |
| `.claude-plugin/`, `.mcp.json` | The Claude Code plugin |

Plans and limits: [clawmessenger.com/plans-and-limits](https://www.clawmessenger.com/plans-and-limits). MCP server details: [clawmessenger.com/mcp](https://www.clawmessenger.com/mcp).

## License

MIT
