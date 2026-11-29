---
name: reply-to-linkedin-comments
description: Reads the comments received on the user's LinkedIn posts through MagicPost, drafts replies and sends the approved ones. Use when the user asks to answer or triage comments on a post.
---

# Reply to comments on your LinkedIn posts with MagicPost

Needs the MagicPost MCP server (`https://mcp.magicpost.in/mcp`). Tools are written `MagicPost:tool_name`; in Claude Code the default server name is `magicpost`.

Scope: comments left under the user's OWN published posts. For comments on other people's posts, use `MagicPost:engage_with_post`.

## Steps

1. **Find the post.** `MagicPost:list_my_posts` with `status: "published"` gives `id` (use it as `post_id`). For a post published outside MagicPost, take `linkedin_activity_id` from `MagicPost:list_linkedin_post_metrics`.
2. **Read the comments.** `MagicPost:list_received_comments` with exactly one of `post_id` or `linkedin_activity_id`. It reads what MagicPost already stored and costs nothing.
3. **Check freshness.** Compare `comments_stored` with `post.comments_on_linkedin` and read `last_sync.finished_at`.
   - Fresh enough: go on.
   - Stale or missing comments: ask the user, then `MagicPost:sync_received_comments`. Wait about a minute and read again. Each sync uses one unit of a quota of 10 per 24 hours (`sync_quota` in the answer). On `comment_sync_quota_reached`, work with the stored comments.
   - `synced: false`: the post was just published and is not imported yet. Try later.
4. **Triage.** A comment is unanswered when `is_mine` is false and no comment with `is_mine: true` has it as `parent_comment_id`. Sort the unanswered ones: questions first, then objections, then thanks. Skip comments whose `text` is empty.
5. **Draft.** One reply per comment, in the user's voice, answering what was asked. Maximum 1,250 characters. Leave a blank and say so when the answer needs a fact only the user has. For an @mention, paste a `mention` from `MagicPost:search_mentions`.
6. **Show and wait.** For each: the commenter's role, their comment, the draft. The user approves, edits or skips each reply.
7. **Send the approved ones.** One call to `MagicPost:reply_to_comment` per comment with `comment_id` (copied from step 2, never invented), the same post reference, and `text`. Add `reaction_type` to react to the comment in the same call.
8. **Report.** Relay `message_for_user`: replies are queued and it says when each one goes out. `MagicPost:list_engagement_queue` shows pending, sent and failed.

## Ask the user before

- Sending any reply: it is public. One approval per reply, on the final text.
- Running a sync: it spends quota.
- Reacting to comments in bulk.

## Pacing rules the queue applies

- Replies: 200 per rolling 24 hours on the user's own posts, 20 per hour, 75 seconds to 3 minutes after the previous comment or reply.
- Reactions to comments: 100 per 24 hours (MagicPost app included), 30 per hour, 30 to 90 seconds apart.
- Ten replies in a row is fine: call once per comment, they are spread over the next minutes.
- If the reaction is refused, the reply sent in the same call is not queued.

## Undo

- Not sent yet: `MagicPost:cancel_queued_engagement` with the `id`.
- `remove_reaction: true` removes the user's reaction right away.

## Limits

- Comments are collected by MagicPost's data provider when a sync runs. They are not live. Replies and reactions are sent through LinkedIn's official API from the connected account.
- Failed items in the queue are not retried: report them.
- Commenters are real people: quote their role and their words to the user, and keep their names out of anything shared outside the conversation.
