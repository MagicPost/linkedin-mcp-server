---
name: linkedin-engagement-routine
description: Runs a daily LinkedIn engagement session from the MagicPost feed, drafting comments and queuing likes and comments after approval. Use when the user asks what to comment on today.
---

# LinkedIn engagement routine with MagicPost

Needs the MagicPost MCP server (`https://mcp.magicpost.in/mcp`) and the Engagement feature of the user's plan. Tools are written `MagicPost:tool_name`; in Claude Code the default server name is `magicpost`.

The feed holds recent posts from the people the user put in their own MagicPost lists. Likes and comments are queued and paced. Nothing is posted the instant a tool is called.

## Session, step by step

1. **Where the user stands.** `MagicPost:get_engagement_activity` (view `summary`): goals, `likes_left`, `comments_left`.
2. **Room left today.** `MagicPost:list_engagement_queue`: `capacity` per type (`done_last_24h`, `queued`, `next_free_slot`) and any `failed` item. Report failed items, they are not retried.
3. **Posts to engage with.** One call to `MagicPost:get_engagement_feed` with `status: "to_engage"` and `time_range: "week"` (or `"today"`). Add `list_id` from `MagicPost:list_engagement_lists` to stay inside one list. Each post gives `post_urn`, the full `text`, the author with `comments_on_your_posts` and `lead_fit`, and `engagement` (what is done or already queued).
4. **Pick with the user.** Rank by: author is a lead (`lead_fit` A or B), author already comments on the user's posts, post is recent. Skip any post where `comment_queued` or `reaction_queued` is true.
5. **Draft.** One comment per chosen post, written from the post text: add a fact, an example or a real question. Maximum 1,250 characters. For an @mention, paste a `mention` from `MagicPost:search_mentions`.
6. **Show every draft and wait.** List post (author role, first line), reaction, comment text. The user approves, edits or drops each one.
7. **Queue the approved ones.** One call to `MagicPost:engage_with_post` per post, with `post_urn`, `reaction_type` and `comment` together: they go out as one visit, the reaction a few seconds before the comment.
8. **Report.** Relay `message_for_user` (it says when each action goes out) and what `capacity` has left.

## Ask the user before

- Queuing any comment: it is public and signed with their name. No batch approval of text they have not read.
- Queuing more than `capacity` allows.
- `MagicPost:manage_engagement_feed` (goals, hide a post) and `MagicPost:manage_engagement_list` (add or remove a person): these change what the app shows.
- `MagicPost:manage_engagement_gesture` to edit or delete a published comment.

## Pacing rules the queue applies

- Per rolling 24 hours: 100 comments and 100 reactions on other people's posts, actions made in the MagicPost app included.
- Per hour: 20 comments, 30 reactions.
- Gap: 75 seconds to 3 minutes between comments, 30 to 90 seconds between reactions.
- An action that cannot go out within 12 hours is not queued (`engagement_not_queued`). Tell the user, do not retry.
- Twenty posts in a row is fine: call once per post, the queue spreads them out.

## Do not

- Retry on `engagement_forbidden` (the plan has no Engagement feature) or `trial_engagement_cap_reached`.
- Queue the same like or comment twice. A queued action already counts as done in the feed.
- Call `get_engagement_feed` in a loop: each read counts as a visit to the Engagement page.
- Post the same comment under several posts.

## Undo

- Before it goes out: `MagicPost:cancel_queued_engagement` with the `id`. Cancelling a comment does not cancel the reaction queued with it.
- After: `MagicPost:manage_engagement_gesture` (`unlike`, `edit_comment`, `delete_comment`). Undoing gives no room back in the limits.

## Limits

- The feed only shows people the user follows in MagicPost lists, not the whole LinkedIn feed.
- The `daily` view (8 recommended posts) needs a paying account and 20 posts engaged in the last 7 days.
- Likes and comments are sent through LinkedIn's official API from the connected account. Feed posts are collected by MagicPost's data provider.
