# AEO Spotlight agent — Claude Code plugin

Run your [AEO Spotlight](https://aeospotlight.com) account with Claude as your agent. AEO Spotlight
monitors how AI engines (ChatGPT, Gemini, Google AI Overviews, Perplexity, DeepSeek, Grok, Claude,
Microsoft Copilot) answer the questions your customers ask, and shows where your brand is missing and which
pages AI cites instead.

With this plugin, Claude can do the day-to-day work through the AEO Spotlight API:

1. check your account and credits,
2. finish drafts already in progress,
3. pick one suggested topic with evidence behind it,
4. draft a page from real sources (yours, or ones it researches),
5. run the fact-check and remove claims the sources don't support,
6. **propose** the page for publishing — you approve it by email or in the app.

It never publishes on its own, and it stops at the daily credit ceiling you set on the key.

## Install (Claude Code)

```
claude plugin marketplace add AdamTheRock/aeo-spotlight-claude-plugin
claude plugin install aeo-spotlight-agent@aeo-spotlight
```

Then ask Claude: *"Run my AEO for today."*

## Setup

1. In AEO Spotlight, open **Developer API keys** (`https://aeospotlight.com/developer-api-keys`) and create a
   key with the `read_write` scope. Turn on **This is an AI agent key** and set a **Daily credit ceiling**.
   You don't need the `publish` scope — the plugin only proposes.
2. Make the key available to Claude Code as the environment variable `AEO_SPOTLIGHT_API_KEY`
   (for example in your shell profile). Never paste the key into a chat.

The public API is in beta and included in the Professional and Agency plans. API reference:
`https://api.aeospotlight.com/llms-full.txt`.

## What it will not do

- Publish without your approval.
- Add facts, figures or claims its sources don't support — the fact-check blocks those.
- Promise that a page will be cited or ranked by an AI engine.

## License

MIT
