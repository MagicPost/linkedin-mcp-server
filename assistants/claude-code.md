# Claude Code LinkedIn MCP: MagicPost in Claude Code

One command, one sign-in. Nothing to install: the server is hosted.

| | |
|---|---|
| **Server URL** | `https://mcp.magicpost.in/mcp` |
| **Authentication** | Sign-in to MagicPost (OAuth), started from `/mcp` |
| **MagicPost plan** | Creator and above, or the free trial ([pricing](https://magicpost.in/pricing)) |

## Steps

```bash
claude mcp add --transport http magicpost https://mcp.magicpost.in/mcp
```

1. Run the command. Add `--scope user` to have the server in all your projects, or `--scope project` to write it to `.mcp.json` for the team.
2. In Claude Code, type `/mcp`, select `magicpost` and sign in to MagicPost in the browser. `claude mcp login magicpost` does the same from a shell.
3. Check with `claude mcp list`. MagicPost shows a **Claude Code** row under **Your connections**.

Already have MagicPost as a connector on your Claude account? Per the Claude Code documentation, it is available automatically when Claude Code is signed in with that claude.ai account. A server added by command takes precedence over a connector at the same URL.

## Limits

- Claude Code added by command is a separate connection from Claude on the web.
- Claude Code warns when a tool answer passes 10,000 tokens and stops at 25,000 by default (`MAX_MCP_OUTPUT_TOKENS`). `list_linkedin_post_metrics` is paged: 100 posts per call at most, with a cursor.
- Connectors from claude.ai do not load when an API key or a cloud provider is the active credential: add the server by command.
- The upload slot for a local file is short-lived (900 seconds when we ran it).
- Post generation: 3 per minute, 20 per day, 50 per week per account.

## Three prompts to start

| Prompt | Tools |
|---|---|
| "Read release-notes.md and turn it into a four-slide carousel on a new draft." | `create_or_update_post`, `attach_html_slides` |
| "Attach build-time.png from this folder to a new draft and write its alt text." | `create_or_update_post`, `prepare_post_media_upload`, `complete_post_media_upload` |
| "List my posts published this month with their metrics and write them to a CSV file." | `list_linkedin_post_metrics` |

Full guide, with the recorded runs, and the Cursor and Codex configuration: <https://magicpost.in/features/linkedin-mcp/claude-code>

Also in [Français](https://magicpost.in/fr/features/linkedin-mcp/claude-code), [Deutsch](https://magicpost.in/de/features/linkedin-mcp/claude-code), [Español](https://magicpost.in/es/features/linkedin-mcp/claude-code), [Italiano](https://magicpost.in/it/features/linkedin-mcp/claude-code), [Nederlands](https://magicpost.in/nl/features/linkedin-mcp/claude-code), [Português (Brasil)](https://magicpost.in/pt-br/features/linkedin-mcp/claude-code).

See also [cursor.md](cursor.md) and [codex.md](codex.md).
