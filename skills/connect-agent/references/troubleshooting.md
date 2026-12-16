# When the test fails

Read `error` and `hint` first: they're written to be acted on. The usual causes:

| What the test saw | Fix |
|---|---|
| 404 or 405 | The endpoint isn't deployed, or the path is wrong. Use the deployed URL and the exact route, with `POST`. |
| 401 from Supabase | The edge function needs `verify_jwt = false` in `supabase/config.toml`. |
| 401 from your own code | The signature check is failing. Check the secret matches the line's `webhook_secret` and that you hash the raw body before parsing. |
| A login page, or 302 to one | The route is behind auth middleware or a protected preview. Exclude it, or use the production URL. |
| An HTML page | That's the site's URL, not the endpoint's. |
| Timed out after 10 seconds | Answer at once with an empty `200`, then send the answer through `/reply` within 5 minutes. |
| 500 | Read the deployment's logs (for example `wrangler tail`, `vercel logs`). A missing secret is common. |
| Answered a request with a wrong `X-Arrow-Signature` | Only checked when `phone_login` is on. Verify the signature and answer `401` on mismatch. |
| Warnings about length or markdown | Not a failure. Shorten replies to under 300 characters and send plain text. |

Setup key errors:

| `error.code` | Meaning |
|---|---|
| `setup_token_expired` | Over 60 minutes old. Ask the user for a new one (**Regenerate key** in the wizard). |
| `setup_token_revoked` | A newer key exists. Ask for it. |
| `setup_token_used` | The line is already live. Use an account key to change it. |
| `setup_token_required` | An API key was sent to `/v1/setup`. Use the setup key there. |
| `rate_limited` | Wait the `Retry-After` seconds. Setup allows 30 attempts an hour. |

On a line that was already live, a failing endpoint keeps the old connection (`kept_previous_connection: true`), so texters aren't affected while you fix it.
