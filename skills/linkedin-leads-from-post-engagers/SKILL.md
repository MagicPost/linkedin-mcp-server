---
name: linkedin-leads-from-post-engagers
description: Lists who liked or commented on the user's LinkedIn posts, scored against their ICP in MagicPost, and sends chosen leads to a CRM. Use for "who engaged", leads from a post, or CRM push.
---

# Leads from the people who engage with your posts

Needs the MagicPost MCP server (`https://mcp.magicpost.in/mcp`) and the Leads module on the account. Tools are written `MagicPost:tool_name`; in Claude Code the default server name is `magicpost`.

How it works: MagicPost reads who liked or commented on a post, scores each person against the user's ICPs (levels A, B, C; a D is discarded), and can pass the kept leads to a connected CRM.

## Reading is free, three calls spend or write

| Call | Effect |
|---|---|
| `list_icps`, `get_leads_summary`, `list_leads`, `get_lead`, `get_detection_status` | Read only, no credit |
| `detect_leads` | 1 credit per person scored A, B or C. D costs nothing. The total is unknown before the run |
| `score_icp_leads` with `mode: "score"` | Same price, on leads already stored |
| `send_leads_to_crm` | Writes in the user's CRM. Hard to undo |

## Workflow

1. **Read the setup.**
   - `MagicPost:list_icps`: keep ICPs with `archived_at: null` and `digest_status: "ready"`.
   - `MagicPost:get_leads_summary`: `leads_remaining` and `period_end`.
   - `MagicPost:get_detection_status`: `all_terminal` must be true before a new detection.
2. **Answer from stored leads first.** `MagicPost:list_leads` with `icp_id` and `level: "A"`, then `"B"`. `limit` goes up to 100; page with `offset` while `has_more` is true. `MagicPost:get_lead` gives the reasoning, the posts the person reacted to and `deliveries` (what already went to a CRM).
   - `contact_status` filters only statuses set by hand. A lead never touched has `contact_status: null`: to find people not contacted yet, list without that filter.
3. **Detect on a post only when the user asks for new leads.**
   - Find the post with `MagicPost:list_my_posts` (`status: "published"`) or `MagicPost:list_linkedin_post_metrics`.
   - First call `MagicPost:detect_leads` with `post_urn`. `confirm` defaults to true, so nothing starts: the answer is `warning: "credits_consumption"` with the ICPs targeted, the credits left, `crm_destinations` and `email_recap_enabled`.
   - Show the user all four. After a clear yes, call again with `confirm: false`.
   - Poll `MagicPost:get_detection_status` until `all_terminal` is true (usually 2 to 15 minutes), then go back to step 2.
4. **Send to a CRM only on request.**
   - `MagicPost:manage_crm_connections` with `action: "list"` returns connections and routes (`destination_id`).
   - Show the user the leads (role, level, ICP) and the route. After a clear yes, call `MagicPost:send_leads_to_crm` with `lead_ids` (up to 200) and `destination_id`.
   - Relay `message_for_user` and every entry of `refused` with its reason: `excluded`, `already_sent`, `not_found`.

## Ask the user before

- `detect_leads` with `confirm: false`: credits left, ICPs targeted, CRM routes that will receive leads automatically, recap email on or off. Never promise a cost.
- `score_icp_leads` in `score` mode: the remaining credits returned by its first call.
- `send_leads_to_crm`: the exact list and the destination.
- `connection_id` with several active routes (`ambiguous_connection`): ask which route.

## Never

- Ask for a CRM key, token or webhook URL in the chat. Use `manage_crm_connections` with `action: "create_connect_link"` and give the link.
- Work around an exclusion. A lead refused as `excluded` stays out.
- Retry on `leads_quota_exhausted` (402) or loop on `detection_in_progress` (409): one detection runs at a time per account.
- Announce a detection when the answer is `success: false` with `queued: 0` (`already_synced`): nothing was launched.

## Limits

- Detection works on the user's own posts synced to the connected LinkedIn profile. Direct reposts are excluded.
- Profile data of engagers comes from MagicPost's data provider. Publishing goes through LinkedIn's official API.
- Lead data is personal data: quote only what the user needs and do not copy profiles into other tools without being asked.
