# MagicPost LinkedIn MCP in Cursor

| | |
|---|---|
| **Server URL** | `https://mcp.magicpost.in/mcp` |
| **Authentication** | Sign-in to MagicPost (OAuth), when Cursor prompts you |
| **MagicPost plan** | Creator and above, or the free trial ([pricing](https://magicpost.in/pricing)) |

## Steps

1. Add this block to your `mcp.json` file ([example file](../examples/cursor-mcp.json)). Cursor's documentation places it at `~/.cursor/mcp.json` for every project, or at `.cursor/mcp.json` inside one project.

```json
{
  "mcpServers": {
    "magicpost": {
      "url": "https://mcp.magicpost.in/mcp"
    }
  }
}
```

2. Log in to MagicPost when Cursor prompts you, check the account email on the authorization page and click **Authorize**.

Cursor then has its row under **Your connections** in MagicPost.

## Limits

- Cursor's documentation says it asks for approval before using an MCP tool by default.
- No API key belongs in this block: the sign-in replaces it. The [API key example](../examples/api-key-mcp.json) is for automation tools and scripts.
- Local files go through `prepare_post_media_upload` and `complete_post_media_upload`, which need outbound HTTPS from your machine.

## Three prompts to start

| Prompt | Tools |
|---|---|
| "Read CHANGELOG.md and draft a LinkedIn post about this release. Save it as a draft, do not schedule it." | `generate_post` |
| "Turn the three points of that draft into a carousel and attach it." | `attach_html_slides` |
| "What is scheduled this week, and is Thursday free?" | `get_calendar` |

The configuration is also described on the Claude Code page of the site: <https://magicpost.in/features/linkedin-mcp/claude-code>

Also in [Français](https://magicpost.in/fr/features/linkedin-mcp/claude-code), [Deutsch](https://magicpost.in/de/features/linkedin-mcp/claude-code), [Español](https://magicpost.in/es/features/linkedin-mcp/claude-code), [Italiano](https://magicpost.in/it/features/linkedin-mcp/claude-code), [Nederlands](https://magicpost.in/nl/features/linkedin-mcp/claude-code), [Português (Brasil)](https://magicpost.in/pt-br/features/linkedin-mcp/claude-code).
