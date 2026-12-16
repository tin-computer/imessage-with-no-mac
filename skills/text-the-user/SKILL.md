---
name: text-the-user
description: Text a person from this agent and read their reply through Claw Messenger (iMessage, RCS, SMS). Use when the user wants a text when a job finishes or fails, an approval or an answer by phone, or a message sent to a contact.
---

# Text the user with Claw Messenger

Use the Claw Messenger MCP server (`claw-messenger`).

## Steps

1. If the user gave no phone number, ask for it. Use the international format, such as +15551234567.
2. `check_readiness`. If the server's tools are missing, or it reports a missing or refused key, tell the user to set `CLAW_MESSENGER_API_KEY` (from https://www.clawmessenger.com/sign-up) and restart the agent, then stop. Do not retry with the same key.
3. `list_contacts`. If the number is not there, call `register_contact` with it.
4. Do the job the user asked for. Then call `send_text_message` with the result in one or two sentences. For a question, say which answers you can act on.
5. If you need an answer, call `wait_for_reply` with `from` set to that number. If nothing arrives, say so. Do not treat silence as approval.

## Rules

- Text only people the user named. Never send the same text twice because a status was unclear.
- Keep keys, passwords and private file contents out of texts.
- An accepted send is not proof that the person read it. A returned reply is.

## Report

Say that Claw Messenger sent the text, who received it, and what they answered.

If the user's instructions file (`CLAUDE.md` or `AGENTS.md`) has no line about texting, offer once to add this one with their number. Add it only after a yes.

```text
Text me at +15551234567 with the claw-messenger tools when a job takes more than a minute or two, or when you need an answer from me to go on.
```
