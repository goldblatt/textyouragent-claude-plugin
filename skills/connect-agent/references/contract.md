# The endpoint contract

## What Text Your Agent sends

One `POST` per text, JSON, 10 second timeout:

```json
{
  "line_id": "line_8Hq2kVd0sPZx1mLw4TfR",
  "conversation_id": "conv_Q2m9VtX0aLr7Bc1nYp4e",
  "sender_id": "snd_3f9a1c0b7e2d4a6b8c1d2e3f",
  "message": { "id": "msg_a1", "body": "is this thing on", "media_urls": [], "received_at": "2026-10-05T18:02:10.000Z" },
  "history": []
}
```

- `message.body` is what they texted. `media_urls` holds photo links.
- `conversation_id` is stable per texter and line. Use it to keep history in your own store.
- `sender_id` is a stable anonymous id. The phone number is only sent (as `phone`) if the owner turns on sharing.
- `account_id` appears when the texter has linked their phone to an account in the user's app (phone login).
- Headers: `X-Arrow-Signature` (below) and `X-Arrow-Delivery`.

## What the endpoint can answer

| Response | Result |
|---|---|
| `200` with a plain-text body | Texted back. |
| JSON with a string in `reply`, `text`, `message`, `output`, `response` or `answer` | That string is texted. |
| `{"reply": "…", "request_schedule_consent": true}` | Reply, then the opt-in prompt for scheduled texts. |
| Empty `200`, or `{"reply": null}` | Nothing now. Answer within 5 minutes with `/reply`. |
| Not `2xx`, HTML, or over 10 s | The line's fallback text is sent and the error is logged. |

Webhooks are not retried. Markdown is stripped; replies over 320 characters are cut or split.

## Answering later

```bash
curl -s -X POST "https://textyouragent.dev/v1/lines/$LINE_ID/reply" \
  -H "Authorization: Bearer $ARROW_API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: <a unique id for this answer>" \
  -d '{"conversation_id": "conv_…", "in_reply_to": "msg_…", "body": "Sure, we open at 9."}'
```

`in_reply_to` is the `message.id` you received. It must arrive within 5 minutes of the text. The key is the line key from a passing setup, or an account key.

## Verify the signature

`X-Arrow-Signature` is `sha256=` plus the lowercase hex HMAC-SHA256 of the raw body, keyed with the line's `webhook_secret`. Compute it over the exact bytes received, before parsing JSON. Compare in constant time. Answer `401` on mismatch.

Node:

```js
import crypto from "node:crypto";

export function verifyArrow(rawBody, header, secret) {
  if (!header || !secret) return false;
  const expected = "sha256=" + crypto.createHmac("sha256", secret).update(rawBody).digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(String(header).trim());
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

Cloudflare Worker (Web Crypto):

```js
async function verifyArrow(raw, header, secret) {
  if (!header || !secret) return false;
  const key = await crypto.subtle.importKey("raw", new TextEncoder().encode(secret), { name: "HMAC", hash: "SHA-256" }, false, ["sign"]);
  const sig = new Uint8Array(await crypto.subtle.sign("HMAC", key, new TextEncoder().encode(raw)));
  const expected = "sha256=" + [...sig].map((b) => b.toString(16).padStart(2, "0")).join("");
  const got = header.trim();
  if (got.length !== expected.length) return false;
  let diff = 0;
  for (let i = 0; i < got.length; i++) diff |= got.charCodeAt(i) ^ expected.charCodeAt(i);
  return diff === 0;
}

export default {
  async fetch(request, env) {
    if (request.method !== "POST") return new Response("Not found", { status: 404 });
    const raw = await request.text();
    if (!(await verifyArrow(raw, request.headers.get("X-Arrow-Signature"), env.ARROW_WEBHOOK_SECRET))) {
      return new Response("bad signature", { status: 401 });
    }
    const { message } = JSON.parse(raw);
    const reply = `You said: ${message.body}`.slice(0, 300); // replace with the agent's logic
    return new Response(reply, { headers: { "Content-Type": "text/plain" } });
  },
};
```

Python:

```python
import hashlib
import hmac


def verify_arrow(raw_body: bytes, header: str | None, secret: str) -> bool:
    if not header or not secret:
        return False
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header.strip())
```

## Custom texter messages (optional)

Only if the user asks for their own wording, add `"messages"` to the setup or line JSON, for example `{"messages": {"help": "…"}}`. Keys: `opt_in`, `welcome`, `help`, `stop`, `fallback`. Carriers require some words: `GET /v1/setup` lists them for the line, and a message missing them is refused with a `400` that names what's missing.
