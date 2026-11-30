# Gemini LinkedIn connector: MagicPost in Gemini

Where your Google account can add a custom MCP server, Gemini connects to MagicPost with one address and a sign-in.

| | |
|---|---|
| **Server URL** | `https://mcp.magicpost.in/mcp` |
| **Authentication** | OAuth. Leave client ID and client secret empty |
| **MagicPost plan** | Creator and above, or the free trial ([pricing](https://magicpost.in/pricing)) |
| **Gemini access** | Google decides which Gemini products, account types and countries can add a custom MCP server, and may require a paid plan |

## Steps

1. Check in the Gemini settings that you can add a custom MCP connector. The Gemini help center has the current path.
2. In MagicPost, open **API & MCP**, click **Connect a tool**, choose **Gemini** and copy the address.
3. In Gemini, add the custom MCP connector, paste the address and choose **OAuth**.
4. On the MagicPost authorization page, check the account email and click **Authorize**.

## Limits

- If the option is missing on your Google account, nothing on the MagicPost side makes it appear. The same address works in [Claude](claude.md), [ChatGPT](chatgpt.md) and [Perplexity](perplexity.md).
- Gemini CLI is a separate product. Its documentation describes `gemini mcp add --transport http <name> <url>` and `/mcp auth <name>`; MagicPost's guide does not cover that route.
- Scheduling on a day or a slot that already has a post returns a warning the assistant must show you first.

## Three prompts to start

| Prompt | Tools |
|---|---|
| "Save these notes as a LinkedIn draft, without rewriting them." | `create_or_update_post` |
| "When should I post for a United States audience?" | `get_recommended_posting_times` |
| "Which post formats work best for me compared with creators of my size?" | `get_insights` |

Full guide: <https://magicpost.in/features/linkedin-mcp/gemini>

Also in [Français](https://magicpost.in/fr/features/linkedin-mcp/gemini), [Deutsch](https://magicpost.in/de/features/linkedin-mcp/gemini), [Español](https://magicpost.in/es/features/linkedin-mcp/gemini), [Italiano](https://magicpost.in/it/features/linkedin-mcp/gemini), [Nederlands](https://magicpost.in/nl/features/linkedin-mcp/gemini), [Português (Brasil)](https://magicpost.in/pt-br/features/linkedin-mcp/gemini).
