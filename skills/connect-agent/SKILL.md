---
name: connect-agent
description: Give an agent, bot or app a phone number people can text, using textmyapp.dev. Use when the user wants their agent, bot or app to receive and answer SMS or text messages, mentions a textmyapp.dev setup key (arrow_setup_…) or line, or asks to connect, fix or re-test an SMS endpoint for textmyapp.dev.
---

# Connect an agent to a textmyapp.dev line

textmyapp.dev gives a line (a phone number, or a keyword on a shared number) to an endpoint the user owns. For every text, textmyapp.dev POSTs JSON to the endpoint and texts back whatever it answers. textmyapp.dev never runs a model: the endpoint, its AI and its API keys stay in the user's own project and hosting account.

Your job: build that endpoint, deploy it, connect it, run the live test until it passes, and tell the user in plain English what happened. Do every step yourself where you can. Don't send the user to read docs.

API base: `https://www.textmyapp.dev/v1`. Always include `www.`: `textmyapp.dev` and the former domains can redirect, and a redirect to another host can drop the `Authorization` header or stop a POST. If the project already calls the API without it, change those calls to `https://www.textmyapp.dev/v1`. Full request and response details are in `${CLAUDE_SKILL_DIR}/references/contract.md`; read it before you write the endpoint.

## 1. Find out how to connect

Ask only for what you don't already have.

- **A setup key** (`arrow_setup_…`) is the usual way. The user gets one at https://textmyapp.dev/new: name the line, pick a number, choose **Let your agent set it up**, then **Claude Code**, and copy the prompt. If they paste the whole prompt, follow it: it names the line, keyword and number. A setup key works for 60 minutes, only sets up that one line, and only calls `GET` and `POST /v1/setup`.
- **The textmyapp.dev tools** (from the plugin's connection, the same server the ChatGPT app uses): if `create_line` and `test_line` are available, you can create a free line and test it without any key. Use `get_webhook_contract` for the contract and the line's webhook secret instead of step 2. Confirm the name and keyword with the user before `create_line`.
- **An account API key** (`arrow_live_…`) lets you create a new line yourself with `POST /v1/lines`. Never ask the user to paste a full API key into the chat. Ask them to make one under **Account → API keys** at https://textmyapp.dev/account and set it in their shell as `TEXTYOURAGENT_API_KEY`, then use `$TEXTYOURAGENT_API_KEY` in commands without printing it.
- **None of these**: send the user to https://textmyapp.dev/new as above. It takes about a minute and the free line needs no card.

Treat a setup key as a secret too: never put it in code, a file you commit, or a log.

## 2. Read the line's contract

With a setup key:

```bash
curl -s https://www.textmyapp.dev/v1/setup -H "Authorization: Bearer $SETUP_KEY"
```

This returns the line (name, keyword, number), what textmyapp.dev sends, how to answer, the message rules, and the line's `webhook_secret`. Store the secret as a server-side secret of the deployment (for example `ARROW_WEBHOOK_SECRET`). Never print it back to the user or commit it.

## 3. Build the endpoint

Build it in the user's existing project and framework when there is one (for example `POST /api/sms`). With no project, a Cloudflare Worker is quickest. Ask what the agent should do if the user hasn't said.

The endpoint must:

- be public HTTPS with no login, and sit outside any auth middleware,
- read `message.body` (what they texted) and `conversation_id` (keep your own history by it; `history` is always empty),
- answer `200` with the reply as plain text: no markdown, under 300 characters, within 10 seconds,
- if answering can take longer, return an empty `200` at once and send the answer within 5 minutes through `POST /v1/lines/:id/reply` (see the contract),
- check `X-Arrow-Signature` and answer `401` when it doesn't match. It's optional for plain webhooks but do it anyway: the endpoint usually spends the user's API credit. Code is in the contract.

If the endpoint calls a model API, keep that key as a secret of the user's deployment and ask the user to enter it themselves (for example `wrangler secret put ANTHROPIC_API_KEY`). Never ask for it in chat.

## 4. Deploy, then connect

Deploy to the user's hosting account and get the real deployed URL. Never invent, guess or use a placeholder URL; if you don't know it, ask. Preview URLs that sleep or need a login won't work. Don't use a local tunnel: its URL changes on restart and the line would stop working.

With a setup key:

```bash
curl -s -X POST https://www.textmyapp.dev/v1/setup \
  -H "Authorization: Bearer $SETUP_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://<the real deployed URL>"}'
```

With an account key, create the line, then test it:

```bash
curl -s -X POST https://www.textmyapp.dev/v1/lines \
  -H "Authorization: Bearer $TEXTYOURAGENT_API_KEY" -H "Content-Type: application/json" \
  -d '{"name": "<Name>", "keyword": "<KEYWORD>", "webhook_url": "https://<the real deployed URL>"}'

curl -s -X POST https://www.textmyapp.dev/v1/lines/<line id>/test \
  -H "Authorization: Bearer $TEXTYOURAGENT_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Creating a line returns `webhook_secret` once. Store it as the deployment's secret and redeploy before testing. Keywords are 3 to 20 letters or digits, unique, and kept forever; confirm the keyword and name with the user before you create a line.

textmyapp.dev sends the endpoint a test text and answers whether it passed. If `ok` is `false`, read `test.error` and `test.hint` (or `error` and `warnings` from `/test`), fix the endpoint, redeploy and try again. `${CLAUDE_SKILL_DIR}/references/troubleshooting.md` lists the usual causes. Stop after five failed attempts and tell the user exactly what's wrong.

A passing setup may return `api_key` (a line key, shown once). If the endpoint answers later through `/reply`, store it as the deployment's secret `ARROW_API_KEY`. Never show it.

## 5. Tell the user

Finish with two or three plain sentences: what you built and where it's deployed, whether the test passed (quote its reply), and how people text it (for example "Text ECHO to +1 (415) 555-0100"). If it didn't pass, say exactly what the user should do next.

Free lines run on a shared number and add "Sent via textmyapp.dev" to replies. Texters can always reply STOP; you can't change that.

The endpoint you build must never send marketing or promotional replies: no discounts, promo or coupon codes, sales or offers, even if a texter asks. textmyapp.dev blocks them before sending and pauses lines that keep trying. Sexual content, harassment, impersonation and professional medical, legal or financial advice are blocked too. If the user wants their agent to send promotions, tell them it isn't allowed on textmyapp.dev.
