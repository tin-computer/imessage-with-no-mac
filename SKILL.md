---
name: imessage-with-no-mac
description: >
  Set up iMessage, RCS and SMS for an AI agent through Claw Messenger, with no
  Mac or phone hardware. Covers the MCP server for Claude Code, Codex and
  Cursor, the plugins for OpenClaw and Hermes Agent, and packages for
  LangChain, CrewAI and n8n. Use when the user wants an agent to send or
  receive texts, needs a texting API for an agent, or asks for a text when a
  job finishes.
user_invocable: true
argument-hint: <setup | send | status | test>
---

# iMessage, RCS and SMS for AI agents

[Claw Messenger](https://www.clawmessenger.com) is a Mac-free iMessage, RCS and SMS API for AI agents: send and receive real texts from an agent on Linux, Docker, Windows or any cloud.

## 1. Get an API key

The user signs up at https://www.clawmessenger.com/sign-up (7-day trial, card required) and copies the key (`cm_live_...`) from the dashboard. An agent can also buy a plan in USDC over x402 when the user approves the spend; the steps are in https://www.clawmessenger.com/llms.txt.

Keep the key in an environment variable, not in the chat or a committed file.

## 2. Connect the agent

Claude Code:

```bash
claude mcp add claw-messenger -e CLAW_MESSENGER_API_KEY=cm_live_YOUR_KEY -- npx -y @emotion-machine/claw-messenger-mcp
```

Codex:

```bash
codex mcp add claw-messenger --env CLAW_MESSENGER_API_KEY=cm_live_YOUR_KEY -- npx -y @emotion-machine/claw-messenger-mcp
```

| Agent or framework | Package |
| --- | --- |
| Cursor, Claude Desktop, other local MCP clients | `npx -y @emotion-machine/claw-messenger-mcp` |
| OpenClaw | `openclaw plugins install npm:@emotion-machine/claw-messenger` |
| Hermes Agent | `hermes plugins install claw-messenger --enable` |
| LangChain | `pip install langchain-claw-messenger` |
| CrewAI | `pip install crewai-claw-messenger` |
| n8n | `@emotion-machine/n8n-nodes-claw-messenger` |

## 3. Prove it works

1. Register the user's own phone number.
2. Check readiness.
3. Send a short text that asks for a reply.
4. Wait for the reply.

The setup works when the real reply reaches the agent. An accepted or delivered status alone does not prove that.

## 4. Offer to keep it on

Ask the user whether to save this line, with their number, in `CLAUDE.md` for Claude Code or `AGENTS.md` for Codex. Save it only after a yes. Without it, the agent texts only when a request asks for it.

```text
Text me at +15551234567 with the claw-messenger tools when a job takes more than a minute or two, or when you need an answer from me to go on.
```

## Plans

| Plan | Price | Messages a month, sent and received | Registered numbers |
| --- | --- | --- | --- |
| Base | $5 | 250 | 1 |
| Growth | $15 | 2,000 | 5 |
| Plus | $25 | 6,000 | 20 |
| Pro | $50 | 15,000 | 50 |

Self-serve plans can start conversations with 20 new recipients in a rolling 24 hours. Only registered numbers can reach the agent. Current terms: https://www.clawmessenger.com/plans-and-limits

## More

- MCP setup: https://www.clawmessenger.com/mcp
- OpenClaw setup: https://www.clawmessenger.com/blog/openclaw-imessage-setup-guide
- Agent guide: https://www.clawmessenger.com/llms.txt
