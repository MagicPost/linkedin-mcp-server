# Perplexity LinkedIn connector: MagicPost in Perplexity

MagicPost is added to Perplexity as a custom remote connector. Research in Perplexity, then file the idea, draft or schedule in MagicPost.

| | |
|---|---|
| **Server URL** | `https://mcp.magicpost.in/mcp` |
| **Authentication** | OAuth |
| **Transport** | Streamable HTTP |
| **MagicPost plan** | Creator and above, or the free trial ([pricing](https://magicpost.in/pricing)) |
| **Perplexity plan** | A paid Perplexity plan may be required. Perplexity sets this |

## Steps

1. In MagicPost, open **API & MCP**, click **Connect a tool**, choose **Perplexity** and copy the address.
2. In Perplexity, open **Plugins** in the sidebar, select **Add custom**, then **Add MCP connector**, and choose **Remote** (path given by Perplexity's help center; it can change).
3. Enter a name and the address. Under **Advanced**, set **Authentication** to OAuth and **Transport** to Streamable HTTP.
4. Tick the acknowledgement box and add the connector.
5. On the MagicPost authorization page, check the account email and click **Authorize**.

## Limits

- In a Perplexity organization, an administrator must first turn on **Allow members to add custom connectors**, which is off by default.
- If Perplexity says the connector failed, check three things: the exact address, OAuth, Streamable HTTP.
- A MagicPost API key pasted into an older Perplexity connector keeps working until you revoke it.
- The inspiration search runs on MagicPost's catalogue of public posts, gathered by a data provider. It is not a search of LinkedIn through your account.

## Three prompts to start

| Prompt | Tools |
|---|---|
| "Search English LinkedIn posts from the last 90 days that mention a pricing page, ranked by comments." | `search_inspiration_posts` |
| "Add this angle to my notebook, with a note on where it came from." | `add_idea_to_notebook` |
| "Put that idea on Thursday at 9 am in the calendar. Do not write the post yet." | `manage_calendar_idea` |

Full guide: <https://magicpost.in/features/linkedin-mcp/perplexity>

Also in [Français](https://magicpost.in/fr/features/linkedin-mcp/perplexity), [Deutsch](https://magicpost.in/de/features/linkedin-mcp/perplexity), [Español](https://magicpost.in/es/features/linkedin-mcp/perplexity), [Italiano](https://magicpost.in/it/features/linkedin-mcp/perplexity), [Nederlands](https://magicpost.in/nl/features/linkedin-mcp/perplexity), [Português (Brasil)](https://magicpost.in/pt-br/features/linkedin-mcp/perplexity).
