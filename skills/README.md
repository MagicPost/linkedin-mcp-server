# Skills for the MagicPost LinkedIn MCP server

Four [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) for Claude. Each one is a single `SKILL.md` file: when to use it, which MagicPost tools to call and in what order, what to ask you before anything is written on LinkedIn, and the limits.

A skill does nothing alone. Connect the server first (`https://mcp.magicpost.in/mcp`, steps in the [README](../README.md)), then add the skills you want.

| Skill | What it does | Main tools | Writes on LinkedIn |
|---|---|---|---|
| [`linkedin-carousel`](linkedin-carousel/SKILL.md) | Builds a carousel as HTML slides and attaches it to a draft as a PDF document post | `attach_html_slides`, `create_or_update_post`, `get_post` | No, it stops at the draft |
| [`linkedin-leads-from-post-engagers`](linkedin-leads-from-post-engagers/SKILL.md) | Lists the people who reacted to your posts, scored against your ICP, and sends the ones you choose to your CRM | `list_leads`, `get_lead`, `detect_leads`, `send_leads_to_crm` | No. It can spend lead credits and write in your CRM, each after your yes |
| [`linkedin-engagement-routine`](linkedin-engagement-routine/SKILL.md) | Runs an engagement session from your MagicPost feed: goals, queue, posts to engage with, comment drafts | `get_engagement_feed`, `engage_with_post`, `list_engagement_queue` | Yes, likes and comments, queued after you approve each one |
| [`reply-to-linkedin-comments`](reply-to-linkedin-comments/SKILL.md) | Reads the comments on your own posts, finds the unanswered ones, drafts replies | `list_received_comments`, `reply_to_comment` | Yes, replies, queued after you approve each one |

Every skill asks before a public action, a credit spend or a CRM write. Likes, comments and replies never go out all at once: MagicPost queues them and spaces them out.

Each skill has a page on the site with the prompts we ran and the answers the production server returned: [carousel](https://magicpost.in/features/linkedin-mcp/recipes/linkedin-carousel-claude-skill), [leads](https://magicpost.in/features/linkedin-mcp/recipes/linkedin-leads-from-post-engagers), [engagement routine](https://magicpost.in/features/linkedin-mcp/recipes/linkedin-engagement-routine), [replies to comments](https://magicpost.in/features/linkedin-mcp/recipes/reply-to-linkedin-comments). All four are listed under [Claude skills for LinkedIn](https://magicpost.in/features/linkedin-mcp/recipes).

## Install in Claude Code

Skills are folders. Copy the ones you want into your personal skills folder (all projects) or into a project.

```bash
git clone https://github.com/MagicPost/linkedin-mcp-server.git
mkdir -p ~/.claude/skills
cp -r linkedin-mcp-server/skills/linkedin-carousel ~/.claude/skills/
cp -r linkedin-mcp-server/skills/linkedin-leads-from-post-engagers ~/.claude/skills/
cp -r linkedin-mcp-server/skills/linkedin-engagement-routine ~/.claude/skills/
cp -r linkedin-mcp-server/skills/reply-to-linkedin-comments ~/.claude/skills/
```

For one project only, copy them into `.claude/skills/` at the root of that project instead.

Claude Code picks a skill up when your request matches its description. You can also call one by name: `/linkedin-carousel`, `/linkedin-leads-from-post-engagers`, `/linkedin-engagement-routine`, `/reply-to-linkedin-comments`.

The server must be connected in the same Claude Code setup:

```bash
claude mcp add --transport http magicpost https://mcp.magicpost.in/mcp
```

## Install in Claude (claude.ai, desktop app)

Custom skills are uploaded as ZIP files, one per skill, and need code execution turned on. The ZIP must contain the skill folder at its root, and the folder must be named like the skill.

```bash
cd linkedin-mcp-server/skills
zip -r linkedin-carousel.zip linkedin-carousel
zip -r linkedin-leads-from-post-engagers.zip linkedin-leads-from-post-engagers
zip -r linkedin-engagement-routine.zip linkedin-engagement-routine
zip -r reply-to-linkedin-comments.zip reply-to-linkedin-comments
```

Then, in Claude: open **Customize > Skills**, upload each ZIP and turn the skill on. The MagicPost connector must be added in the same account (**Settings > Connectors > Add custom connector**).

Skills do not sync between Claude and Claude Code: install them on each one you use.

## Tool names

The skills write tools as `MagicPost:tool_name`, the name of the connector in Claude. If you registered the server under another name (`magicpost` with the Claude Code command above) and Claude does not find a tool, replace the prefix with that name.

## Requirements

- A MagicPost account with MCP access (Creator plan, Team, Agency, or the free trial).
- The engagement routine needs the Engagement feature, the leads skill needs the Leads module.
- A LinkedIn account connected in MagicPost for anything that publishes, likes, comments or replies.

Tool sequences checked on November 29, 2026 from Claude Code, against the hosted server. The actions that write on LinkedIn or in a CRM (`engage_with_post`, `reply_to_comment`, `detect_leads`, `send_leads_to_crm`) were not sent during that check.
