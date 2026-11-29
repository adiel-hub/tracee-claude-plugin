---
name: answer-social-inbox
description: Go through the social inbox in Tracee (comments and direct messages across the user's networks), draft replies in the brand's voice, and send the ones the user approves. Use when the user asks to answer comments or DMs, clear the inbox, or find leads and questions in their social conversations.
---

# Answer the social inbox

Works through the conversations that wait on the team, one batch at a time, with the person in the loop.

## 1. See what's waiting

- `inbox action=list view=needs_reply` (or `view=leads`, `view=questions`, `view=complaints` when the person asks for one kind). Each conversation has a `thread_id`.
- Group them for the person: leads and questions first, then complaints, then everything else. Say how many there are.

## 2. Draft

For each conversation the person wants to answer:

1. `inbox action=get thread_id` for the full conversation and the post it's on.
2. `inbox action=draft thread_id` for three replies in the brand's voice. When the person said how to answer, add it as `instruction`.
3. Show the person the message and the suggested reply.

## 3. Send what the person approves

- `inbox action=reply thread_id text` with the approved (or edited) text. When the workspace requires approval to publish, the reply waits for a person in Tracee instead; say so.
- `inbox action=close thread_ids=[...]` for conversations that need no answer.

Never send a reply the person hasn't seen. Finish with what was sent, what waits for approval and what is still open.
