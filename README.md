# Qampi plugins

Run LinkedIn outreach from your coding agent with [Qampi MCP](https://qampi.com/mcp).
Find prospects, add them as leads, start a campaign and see who replied,
without leaving Claude Code or Codex.

You need a Qampi account with LinkedIn connected and an API key
(**Settings → API keys** in the Qampi app).

## Claude Code

```bash
claude plugin marketplace add ShivaSingh9927/qampi-plugins
claude plugin install qampi@qampi
```

Claude Code asks for your API key when the plugin is enabled and keeps it in
your system's secure credential store. You can also pick the mode there.

## Codex

```bash
codex plugin marketplace add ShivaSingh9927/qampi-plugins
```

Then install **Qampi** from the plugin directory in Codex.

Codex plugins can't ask for a key yet, so save it once in a file:

```bash
mkdir -p ~/.config/qampi
printf '%s' 'qampi_live_your_key_here' > ~/.config/qampi/api-key
chmod 600 ~/.config/qampi/api-key
```

The Codex plugin runs in read-only mode. To let Codex add leads and run
campaigns, add the server to `~/.codex/config.toml` yourself instead:

```toml
[mcp_servers.qampi]
command = "npx"
args = ["-y", "@qampi/mcp-server"]
env = { QAMPI_MODE = "full" }
```

## Find your first prospects in read-only mode

**Can I find LinkedIn prospects with Claude Code without sending messages?**
Yes. After [setting up Qampi MCP](https://qampi.com/mcp) and connecting LinkedIn,
try this in read-only mode:

> Use `qampi_search_people` to find up to three US founders at B2B software
> companies. Show their profile links and draft one opener here. Don’t save
> leads or send anything.

LinkedIn prospect searches use your monthly search allowance, which depends
on the connected LinkedIn account. A search can use more than one page request.
Run `qampi_status` to check your remaining allowance.

**Can I use Qampi MCP on the Free plan?** Yes. Qampi Free has no time limit
and includes API and MCP access; usage limits still apply. See the
[Qampi pricing and plan comparison](https://qampi.com/pricing) for current
monthly and yearly prices in USD and INR, and included plan allowances.

[Watch the 56-second Claude Code walkthrough](https://qampi.com/blog/connect-linkedin-to-codex-or-claude-code) to see the shortlist, why one prospect fits, and how to draft an opener without sending it.

## Modes

| Mode | What the agent can do |
|---|---|
| `read-only` (default) | Search for LinkedIn prospects and review your account, leads, campaigns and results. The plugin doesn’t expose tools for saving leads or sending messages in this mode. |
| `full` | Also add leads, create campaigns, find emails and, after you say yes, launch campaigns. |

Launching a campaign contacts real people and can't be undone, so the agent
must get an explicit yes from you first.

## What's inside

- `plugins/qampi/` — the plugin: the [Qampi MCP server](https://www.npmjs.com/package/@qampi/mcp-server)
  plus a skill that teaches the agent the safe order of work.
- `.claude-plugin/marketplace.json` — the Claude Code marketplace.
- `.agents/plugins/marketplace.json` — the Codex marketplace.

The MCP server is also listed in the [MCP Registry](https://registry.modelcontextprotocol.io)
as `io.github.ShivaSingh9927/qampi`, for any other MCP client.
