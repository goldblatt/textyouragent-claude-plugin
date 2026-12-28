# textmyapp.dev

Give the agent or app you're building a phone number people can text. Claude builds a small SMS endpoint in your project, deploys it to your hosting account, connects it to a [textmyapp.dev](https://textmyapp.dev) line and runs the live test until it passes. Afterwards, Claude can tell you how your lines are doing, find out why a text went unanswered, and pause, reconnect or adjust a line for you.

textmyapp.dev never runs a model. Your endpoint, its AI and its API keys stay in your own project.

## Use it

Start a free line at [textmyapp.dev/new](https://textmyapp.dev/new), choose **Let your agent set it up**, then **Claude Code**, and paste the prompt into Claude. Or just ask:

- "Give this app a phone number people can text. It should answer questions about our opening hours."
- "Why didn't my texting bot reply this morning?"
- "How many people texted ECHO this week?"
- "Pause my TAROT line."

Commands:

- `/text-your-agent:connect`: build, deploy and connect an endpoint for this project.
- `/text-your-agent:status`: a summary of your lines and anything that needs attention.

The plugin connects Claude to textmyapp.dev's server at `https://www.textmyapp.dev/mcp`, the same one the ChatGPT app uses. Sign in once when Claude asks, and Claude can list, create, test and update your lines and read recent texts. Sending texts, deleting lines, stats and logs use the REST API: create an API key under **Account → API keys** and set it in your shell as `TEXTYOURAGENT_API_KEY`. Claude never asks you to paste keys into the chat.

Claude asks before anything that changes a live line or texts a real person: pausing, reconnecting, editing messages, replying, scheduled sends and deletes.

## Data

The plugin contains instructions and a connection to textmyapp.dev's own MCP server at `www.textmyapp.dev/mcp`: no hooks, no local servers and no code that runs on its own. Claude sends requests only to `textmyapp.dev`, through that connection (after you sign in and click Allow) or with your setup key or API key, and only when you ask for something that needs them. Connecting adds a key named after the app under **Account → API keys**; revoke it there to disconnect. Reading conversations returns what texters sent your line; Claude shows message text only when you ask to see it. The endpoint Claude builds is deployed to your own hosting account and receives each text textmyapp.dev forwards. The plugin itself stores nothing.

textmyapp.dev's [terms](https://textmyapp.dev/terms) and [privacy policy](https://textmyapp.dev/privacy) cover the service.

## Learn more

- [Docs](https://textmyapp.dev/docs)
- [API reference](https://textmyapp.dev/docs/api-reference)
- Support: hi@textmyapp.dev
