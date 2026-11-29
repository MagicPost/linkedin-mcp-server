---
name: linkedin-carousel
description: Designs a LinkedIn carousel as HTML slides and attaches it to a MagicPost draft as a PDF document post. Use when the user asks for a LinkedIn carousel, slides or a swipe post.
---

# LinkedIn carousel with MagicPost

Needs the MagicPost MCP server (`https://mcp.magicpost.in/mcp`). Tools are written `MagicPost:tool_name`. If the server is registered under another name (`magicpost` in Claude Code), use that prefix.

## When to use

- The user wants a carousel (a LinkedIn document post) built from an outline, an article, a transcript or an older post.
- One slide is allowed: it is attached as an image.
- For a photo, a video or a PDF the user already has, use `MagicPost:attach_media_to_post`.

## Workflow

1. **Outline first.** Propose a cover, one idea per slide and a last slide with a single call to action (2 to 20 slides). Write the post text that goes with it. Wait for the user to approve both.
2. **Create the draft.** Call `MagicPost:create_or_update_post` with `content`. Keep `post_id`.
   - Managed account (organisation admin): create with `MagicPost:create_member_post` (`member_user_id`, `content`). `create_or_update_post` answers `use_create_member_post` when asked to create there. Pass the same `member_user_id` to every later call.
3. **Write the slides.** One complete HTML document per slide:
   - `format: "portrait"` is 1080x1350 px, `"square"` is 1080x1080 px. Set `html` and `body` to that exact size with `overflow: hidden`.
   - Allowed: inline CSS, inline SVG, small `data:` images, Google Fonts. Scripts and network are blocked at render time, so no JavaScript, no external image, no external stylesheet.
   - Body text at 32 px or larger, every text block well inside the frame.
   - At most 100,000 characters per slide.
   - Reuse one template: slide number, one headline, one short paragraph.
4. **Attach.** Call `MagicPost:attach_html_slides` with `post_id`, `slides` (all of them, in order), `format`, `title` (shown on the document post) and `alt_text`.
5. **Read the answer.**
   - `success: true` with `kind: "carousel_pdf"`: attached. Report `slides` and any `warnings` (text near an edge, low contrast). Warnings never block.
   - `slide_layout_issues` (422): nothing was attached. Fix the slides named in `issues` (text overflowing, overlapping or cut) and call again with ALL slides. Use `ignore_layout_warnings: true` only when the user accepts the defect.
   - `slides_rate_limited` (429): the account rendered 120 slides in the last hour. Wait, do not loop.
   - `post_not_editable`, or a message asking to cancel the schedule: the post is published or scheduled. Media can only change on a draft.
6. **Check the draft.** Call `MagicPost:get_post`. Expect `media_type: "document"`, one `file_post` entry of type `pdf` and `publication.state: "draft"`. Show the user the post text, the slide titles and the PDF link.
7. **Stop there.** The draft stays a draft until the user asks to schedule or publish it.

## Ask the user before

- Rendering: the outline and the post text.
- `replace_existing: true` on a draft that already has media: name what will be replaced.
- `MagicPost:schedule_post` or `MagicPost:publish_post_now`: the exact day, time and timezone, or an explicit "publish now". Relay same-day and exact-slot warnings before retrying with `confirm_same_day: false` or `confirm_exact_slot: false`. Never schedule or publish on your own initiative.

## Limits

- A carousel is the only media of its post. A poll and media cannot coexist (`poll_media_conflict`).
- `append: true` adds one image after existing images (up to 9). It never adds a carousel.
- Rendering uses no AI credits. The only quota is 120 slides per hour per account.
- On an account in validation mode, a scheduled post waits for approval (`pending_approval: true`) and `publish_post_now` answers `approval_required`.
- Publishing goes through LinkedIn's official API with the account connected in MagicPost. The skill never asks for a LinkedIn password or a session cookie.
