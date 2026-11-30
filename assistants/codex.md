# MagicPost LinkedIn MCP in Codex

| | |
|---|---|
| **Server URL** | `https://mcp.magicpost.in/mcp` |
| **Authentication** | Sign-in to MagicPost (OAuth) |
| **MagicPost plan** | Creator and above, or the free trial ([pricing](https://magicpost.in/pricing)) |

## Steps

The MagicPost app describes the gesture: add a custom MCP connector in Codex and choose the OAuth connection. OpenAI's Codex documentation gives the configuration.

1. Add this table to `~/.codex/config.toml`:

```toml
[mcp_servers.magicpost]
url = "https://mcp.magicpost.in/mcp"
```

2. Run the sign-in, then authorize on the MagicPost page:

```bash
codex mcp login magicpost
```

## Limits

- OpenAI's documentation states that the Codex CLI, the IDE extension and the ChatGPT desktop app share this configuration.
- On a machine without a local browser, the same documentation describes a `--no-browser` option for the login.
- Post generation is capped at 3 per minute, 20 per day and 50 per week per account.

## Three prompts to start

| Prompt | Tools |
|---|---|
| "Summarize what changed in this repository this week and save it as a LinkedIn draft." | `create_or_update_post` |
| "Score that draft for AI-sounding phrasing and fix the flagged passages." | `score_post`, `create_or_update_post` |
| "Give me the metrics of my posts from the last 30 days as a table." | `list_linkedin_post_metrics` |

The configuration is also described on the Claude Code page of the site: <https://magicpost.in/features/linkedin-mcp/claude-code>

Also in [Français](https://magicpost.in/fr/features/linkedin-mcp/claude-code), [Deutsch](https://magicpost.in/de/features/linkedin-mcp/claude-code), [Español](https://magicpost.in/es/features/linkedin-mcp/claude-code), [Italiano](https://magicpost.in/it/features/linkedin-mcp/claude-code), [Nederlands](https://magicpost.in/nl/features/linkedin-mcp/claude-code), [Português (Brasil)](https://magicpost.in/pt-br/features/linkedin-mcp/claude-code).
