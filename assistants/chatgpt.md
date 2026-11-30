# ChatGPT LinkedIn connector: MagicPost in ChatGPT

Add the MagicPost server to ChatGPT as a custom MCP server and ChatGPT can read your LinkedIn numbers, write, schedule and publish.

| | |
|---|---|
| **Server URL** | `https://mcp.magicpost.in/mcp` |
| **Authentication** | OAuth. Leave client ID and client secret empty: MagicPost registers ChatGPT automatically |
| **Transport** | Streamable HTTP |
| **MagicPost plan** | Creator and above, or the free trial ([pricing](https://magicpost.in/pricing)) |
| **ChatGPT plan** | A paid ChatGPT plan may be required to add a custom connector. OpenAI sets this |

## Steps

1. In MagicPost, open **API & MCP**, click **Connect a tool**, choose **ChatGPT** and copy the address.
2. In ChatGPT on the web, add a custom MCP server. OpenAI's developer documentation currently describes it as **Plugins**, the plus button, then **Add custom MCP server**. These menus belong to OpenAI and change.
3. Paste the address as the server URL and choose **OAuth**.
4. On the MagicPost authorization page, check the account email and click **Authorize**.

ChatGPT then has its row under **Your connections** in MagicPost.

## Limits

- OpenAI states that write actions require confirmation by default: expect ChatGPT to ask before it saves, schedules or publishes.
- On a ChatGPT workspace, workspace permissions decide whether a member can add a custom MCP server.
- ChatGPT can pass an image, a video or a PDF from the conversation to a draft that is not scheduled. If the file does not arrive, ask for a MagicPost drop link.
- MagicPost limits how many posts one LinkedIn profile publishes per 24 hours. Over the limit, the answer gives the next free slot.

## Three prompts to start

| Prompt | Tools |
|---|---|
| "Give me my LinkedIn numbers for the last 30 days and my three best posts." | `get_metrics_summary` |
| "Show me four templates for an actionable post." | `list_templates` |
| "Which drafts are waiting in my account?" | `list_my_posts` |

Full guide: <https://magicpost.in/features/linkedin-mcp/chatgpt>

Also in [Français](https://magicpost.in/fr/features/linkedin-mcp/chatgpt), [Deutsch](https://magicpost.in/de/features/linkedin-mcp/chatgpt), [Español](https://magicpost.in/es/features/linkedin-mcp/chatgpt), [Italiano](https://magicpost.in/it/features/linkedin-mcp/chatgpt), [Nederlands](https://magicpost.in/nl/features/linkedin-mcp/chatgpt), [Português (Brasil)](https://magicpost.in/pt-br/features/linkedin-mcp/chatgpt).
