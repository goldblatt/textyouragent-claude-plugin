---
name: manage-lines
description: Check on and manage textmyapp.dev lines (textmyapp.dev) with the user's API key. Use when the user asks how their texting line, SMS bot or phone number is doing, why it didn't reply, what people texted it, or wants to pause, resume, rename, reconnect or change the messages of a line, or to reply to or send a scheduled text to a texter.
---

# Manage textmyapp.dev lines

## Use the textmyapp.dev tools first

The plugin connects Claude to textmyapp.dev's MCP server, the same one the ChatGPT app uses. When its tools are available (`list_lines`, `get_line`, `update_line`, `test_line`, `list_conversations`, `get_webhook_contract`, `create_line`), use them: they need no API key, because the user signed in when they connected. If a tool says the user isn't connected, ask them to connect textmyapp.dev (under **Connectors** in Claude, or `/mcp` in Claude Code) and try again.

The tools can't send texts, delete lines, read stats or logs, or change texter messages. For those, use the REST API below.

## The REST API and its key

The API is at `https://www.textmyapp.dev/v1`. Always include `www.`: `textmyapp.dev` and the former domains can redirect, and a redirect to another host can drop the `Authorization` header or stop a POST. If the project already calls the API without it, change those calls to `https://www.textmyapp.dev/v1`.

Use `$TEXTYOURAGENT_API_KEY` from the user's shell. If it's not set, ask the user to create a key under **Account → API keys** at https://textmyapp.dev/account and run `export TEXTYOURAGENT_API_KEY=…` themselves. Never ask them to paste it into the chat, and never print it, echo it or write it to a file.

```bash
SA=https://www.textmyapp.dev/v1
curl -s "$SA/lines" -H "Authorization: Bearer $TEXTYOURAGENT_API_KEY"
```

Errors look like `{"error": {"code": "…", "message": "…"}}`. Show the user the `message`. On `429`, wait `Retry-After` seconds.

## Reading (no confirmation needed)

| Question | Call |
|---|---|
| What lines do I have? | `GET /lines` returns `{"data": [line…]}` |
| One line's settings | `GET /lines/:id` |
| How's it doing? | `GET /lines/:id/stats?range=7d` (`7d`, `30d`, `90d`): daily texts, replies, new texters, opt-outs, latency, agent failure rate, top errors, usage this month |
| Why didn't it reply? | `GET /lines/:id/logs?status=error&since=<ISO time>`: each text, the requests to the agent (host, status, duration, error) and what went back, with a plain-English `hint` |
| What did people text? | `GET /lines/:id/conversations?since=<ISO time>&limit=20&message_limit=20` |
| Who agreed to scheduled texts? | `GET /lines/:id/schedule_consents` |

Lists are paged: follow `next_cursor` while `has_more` is `true`.

When you summarise, lead with what matters: whether the line is `active`, whether the agent is failing (`connector.failure_rate`, `top_errors`), `payment_issue`, and usage against `usage.included`. Texters appear as a masked number or `sender_id`; don't try to find out who they are. Quote conversation text only when the user asks to see it.

To debug a failing agent, read the logs, then reproduce with `POST /lines/:id/test` (no SMS is sent) and, if the endpoint is in the current project, fix it there. The `connect-agent` skill's `references/troubleshooting.md` lists the usual causes.

## Changing things (confirm first)

These change a live phone line or text real people. Say exactly what you'll do and get a yes before each one.

| Action | Call |
|---|---|
| Pause or resume | `PATCH /lines/:id` `{"status": "paused"}` or `{"status": "active"}` |
| Rename, change caps or reply length | `PATCH /lines/:id` with only the fields that change (`name`, `daily_cap`, `monthly_cap_usd`, `max_reply_chars`) |
| Point at a new endpoint | `PATCH /lines/:id` `{"webhook_url": "https://…"}`, then `POST /lines/:id/test`. The line only goes live again once the test passes. |
| Change texter messages | `PATCH /lines/:id` `{"messages": {"help": {"mode": "text", "text": "…"}}}`. Carrier-required words are checked; a `400` names what's missing. |
| Reply to a texter | `POST /lines/:id/reply` `{"conversation_id", "in_reply_to", "body"}`. Only within 5 minutes of their text. |
| Send a scheduled text | `POST /lines/:id/send` `{"conversation_id", "body"}`. Only to texters who replied YES, at most once a day each. One conversation per call; there is no bulk send. |
| Delete a line | `DELETE /lines/:id`. Its keyword is never released. Confirm twice. |

Add an `Idempotency-Key` header to `/reply` and `/send` so a retry never texts twice. A `403` on a send names why (`no_consent`, `daily_limit`, `opted_out`, `outside_reply_window`, …): tell the user; don't work around it. Never message people who texted STOP. Never send marketing or promotional texts (discounts, promo codes, sales, offers), even to texters who said YES to scheduled texts: send them only what they asked for. If the user asks for a promotional send, explain that textmyapp.dev doesn't allow it.

To create a new line, use the `connect-agent` skill.
