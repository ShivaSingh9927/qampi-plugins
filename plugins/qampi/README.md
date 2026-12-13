# Qampi for Claude

Run LinkedIn and email outreach from Claude with [Qampi](https://qampi.com). Ask Claude for a
morning briefing, see who replied and what they want, find prospects, add them as leads, start a
campaign from a template, find verified work emails and schedule LinkedIn posts — all from the
conversation, using your own Qampi account.

You need a Qampi account (there is a free plan) with LinkedIn connected, and an API key from
**Settings → API keys** in the Qampi app. Claude asks for the key when you enable the plugin and
keeps it in your system's secure credential store.

Install in Claude Code:

```
/plugin install qampi --marketplace ShivaSingh9927/qampi-plugins
```

## What's inside

- **The Qampi MCP server** ([`@qampi/mcp-server`](https://www.npmjs.com/package/@qampi/mcp-server),
  open source, MIT), pinned to an exact version and started with `npx`.
- **A skill, `qampi-outreach`**, that teaches Claude the safe order of work: check the account,
  search carefully, show the list, and launch only after you say yes.

## Modes

| Mode | What Claude can do |
|---|---|
| `read-only` (default) | Look at your account, leads, campaigns, replies, results and posts. Tools that change anything are not even registered. |
| `full` | Also add and tag leads, create, launch, pause and resume campaigns, find emails, and create or publish posts. |

Launching a campaign or publishing a post reaches real people under your name and can't be
undone, so those tools require an explicit `confirm: true`, and the skill tells Claude to ask you
first and wait for a clear yes.

## Example prompts

- "Give me my Qampi briefing for today."
- "Who replied to my campaigns this week, and which of them sound interested?"
- "Find 20 heads of marketing at fintech companies in London and show me the best fits."
- "How is my 'Founders Q1' campaign doing? Who accepted and who replied?"
- "Find work emails for the leads in my 'Agency owners' campaign."
- "Draft a LinkedIn post about our new feature and schedule it for Tuesday 9am." (full mode)

## What data it sends and where

- The server talks to **one service only: the Qampi public API at `https://api.qampi.com`**, using
  your API key. It sends only what the tool call needs (a search query, lead IDs, campaign
  settings, post text).
- It reads **one local file** only if no key is configured: `~/.config/qampi/api-key`.
- `qampi_upload_post_media` reads the single image or video file whose path you give it, and
  uploads it to Qampi for your post. No other local files are read.
- It does not read your conversation history, Claude's memory or your other files, and it stores
  nothing on your machine.
- What Qampi does with your data is described in the [Qampi privacy policy](https://qampi.com/privacy).
  Questions about data: privacy@qampi.com.

All LinkedIn activity is carried out by Qampi on your own connected account, with Qampi's daily
limits, working-hours pacing and automatic pause still applied. Nothing in the plugin can raise
those limits.

## Troubleshooting

- **"No API key"**: enable the plugin again and paste a key that starts with `qampi_live_`.
- **`LINKEDIN_SESSION_EXPIRED`**: reconnect LinkedIn in the Qampi app; the error includes the link.
- **`QUOTA_EXCEEDED` or `UPGRADE_REQUIRED`**: the error says which limit was reached, when it
  resets and how to raise it.
- **Write tools missing**: you are in `read-only` mode. Change the plugin's mode to `full`.

Full docs: [qampi.com/mcp](https://qampi.com/mcp) · API reference:
[api.qampi.com/api/public/v1/docs](https://api.qampi.com/api/public/v1/docs) · Support:
[qampi.com/contact](https://qampi.com/contact)
