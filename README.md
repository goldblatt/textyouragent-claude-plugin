# Text Your Agent

Give the agent or app you're building a phone number people can text. Claude builds a small SMS endpoint in your project, deploys it to your hosting account, connects it to a [Text Your Agent](https://textyouragent.dev) line and runs the live test until it passes. Afterwards, Claude can tell you how your lines are doing, find out why a text went unanswered, and pause, reconnect or adjust a line for you.

Text Your Agent never runs a model. Your endpoint, its AI and its API keys stay in your own project.

## Use it

Start a free line at [textyouragent.dev/new](https://textyouragent.dev/new), choose **Let your agent set it up**, then **Claude Code**, and paste the prompt into Claude. Or just ask:

- "Give this app a phone number people can text. It should answer questions about our opening hours."
- "Why didn't my texting bot reply this morning?"
- "How many people texted ECHO this week?"
- "Pause my TAROT line."

Commands:

- `/text-your-agent:connect`: build, deploy and connect an endpoint for this project.
- `/text-your-agent:status`: a summary of your lines and anything that needs attention.

To manage existing lines, create an API key under **Account → API keys** and set it in your shell as `TEXTYOURAGENT_API_KEY`. Claude never asks you to paste keys into the chat.

Claude asks before anything that changes a live line or texts a real person: pausing, reconnecting, editing messages, replying, scheduled sends and deletes.

## Data

The plugin contains instructions only: no hooks, no servers and no code that runs on its own. Claude sends requests only to `textyouragent.dev`, using your setup key or API key, and only when you ask for something that needs them. Reading conversations returns what texters sent your line; Claude shows message text only when you ask to see it. The endpoint Claude builds is deployed to your own hosting account and receives each text Text Your Agent forwards. The plugin itself stores nothing.

Text Your Agent's [terms](https://textyouragent.dev/terms) and [privacy policy](https://textyouragent.dev/privacy) cover the service.

## Learn more

- [Docs](https://textyouragent.dev/docs)
- [API reference](https://textyouragent.dev/docs/api-reference)
- Support: hi@textyouragent.dev
