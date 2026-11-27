# Prompts for the MagicPost LinkedIn MCP server

Prompts that work once your assistant is connected to `https://mcp.magicpost.in/mcp`. You never name a tool: the right column only shows what the assistant calls, so you know what happens on your account.

Two habits make the difference:

- **Ask to see before it acts.** "Show me the draft before scheduling" or "show me each reply before sending" keeps you in control of what goes out on LinkedIn.
- **Give the source.** A transcript, a link, your notes: `generate_post` accepts up to 150,000 characters of source text and writes in the voice MagicPost learned from your posts.

## Write

| Prompt | Tools |
|---|---|
| "Write a LinkedIn post from this webinar transcript, in my voice. Keep the best story, not the summary." | `generate_post` |
| "Draft three versions of this post with different hooks, and save the one I pick." | `generate_post`, `create_or_update_post` |
| "Which of my templates fits a customer story? Write the post with it." | `list_templates`, `generate_post` |
| "Score this draft and tell me what to fix before I publish." | `score_post` |
| "Find 5 high-performing posts about pricing pages, and tell me what their hooks have in common." | `search_inspiration_posts` |
| "Give me 6 post ideas from my sources, and put the two best in my notebook." | `generate_ideas`, `add_idea_to_notebook` |

## Schedule and publish

| Prompt | Tools |
|---|---|
| "Schedule this draft for Tuesday at 9:00. Warn me if I already have something that day." | `schedule_post` |
| "What are my best times to post this week?" | `get_recommended_posting_times` |
| "Show me everything scheduled for the next two weeks, and the days with nothing planned." | `get_calendar` |
| "Add a first comment with the signup link, 5 minutes after the post goes live." | `schedule_post_comment` |
| "Move Thursday's post to Friday at 8:30." | `cancel_scheduled_post`, `schedule_post` |
| "Tag Sarah Martin and our company page in this post." | `search_mentions`, `create_or_update_post` |

## Visuals and media

| Prompt | Tools |
|---|---|
| "Turn this draft into a 6-slide carousel in our brand colors and attach it." | `attach_html_slides` |
| "Make a quote card from the second paragraph, square format." | `attach_html_slides` |
| "I want to add my own photo to this draft." (the assistant gives you a private drop link) | `create_media_drop_link` |
| "Attach the product screenshot from my media library." | `list_media_library`, `attach_library_media_to_post` |

## Analytics

| Prompt | Tools |
|---|---|
| "Summarize my LinkedIn results for the last 30 days: impressions, followers gained, top 5 posts." | `get_metrics_summary` |
| "Which formats and post lengths work best for me? Compare with similar creators." | `get_insights` |
| "List every post from last quarter with impressions, saves and link clicks, as a table." | `list_linkedin_post_metrics` |
| "Are my numbers fresh? Refresh them if they are more than a day old." | `get_metrics_freshness`, `refresh_my_posts` |
| "Who engages most with my posts: job titles, seniority, companies?" | `manage_audience_analysis`, `get_insights` |

## Comments and engagement

| Prompt | Tools |
|---|---|
| "Show me the comments on yesterday's post that still have no reply." | `sync_received_comments`, `list_received_comments` |
| "Draft a reply to each question, in my tone. Show me each one before sending." | `reply_to_comment` |
| "Like the comments that just say thanks." | `reply_to_comment` |
| "What did the people on my Prospects list post this week? Suggest a comment for the three most relevant." | `get_engagement_feed`, `engage_with_post` |
| "What is waiting in my engagement queue? Cancel the last comment." | `list_engagement_queue`, `cancel_queued_engagement` |

## Leads

| Prompt | Tools |
|---|---|
| "Suggest ICPs from my profile and my recent posts." | `suggest_icps` |
| "Find the leads in the engagement on my last post. Tell me how many credits it costs first." | `detect_leads`, `get_detection_status` |
| "List my A and B leads from this month, with the reason each one fits." | `list_leads`, `get_lead` |
| "Send the A leads to my CRM." | `manage_crm_connections`, `send_leads_to_crm` |
| "Never prospect these three companies." | `manage_lead_exclusions` |

## Teams and agencies

For an administrator of a Team or Agency organisation. Name the person or the client: the assistant finds the account and works on it with that account's voice, credits and approval rules.

| Prompt | Tools |
|---|---|
| "Who on my team posted this month, and who has nothing scheduled next week?" | `list_org_members`, `get_team_activity` |
| "Write a post for Sarah from these notes, in her voice, and schedule it for Wednesday at 10:00." | `generate_post`, `schedule_post` (on Sarah's account) |
| "Compare the last 30 days of my five clients: impressions, posts published, best post each." | `get_org_metrics_summary` |
| "Reply to the comments on Marc's last post, in his tone. Show me each reply first." | `list_received_comments`, `reply_to_comment` (on Marc's account) |
| "Plan the product launch post for everyone in the Sales group on Monday at 9:00." | `list_org_groups`, `manage_org_group` |
| "Which posts are waiting for a client's approval?" | `list_post_discussion` |

## What to expect

- Scheduling on a day or a slot that already has a post returns a warning first. The assistant shows it to you and waits.
- With approval mode on, a scheduled post that is not approved is not published.
- Likes, comments and replies leave through a paced queue, and you can cancel them before they go out.
- A lead detection spends Leads credits: the assistant gets your confirmation, with the credits left, before it starts.

More: [tool list](TOOLS.md), [full catalog with inputs and outputs](https://dev.magicpost.in/mcp/tools).
