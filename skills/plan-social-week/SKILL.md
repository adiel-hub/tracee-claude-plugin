---
name: plan-social-week
description: Plan and schedule a week (or any period) of social media posts in Tracee across the user's channels, based on the brand profile and what performed recently. Use when the user asks to plan a content calendar, fill next week's posts, or keep their LinkedIn, X, Instagram or other channels active.
---

# Plan a week of social posts

Builds a short content plan with the person, then drafts and schedules it in Tracee. Every step uses the Tracee connector.

## 1. Gather context

- `channels` with `action=list`: the connected channels, their `channel_id`, and under `publishing` whether a person approves agent posts. If approval is on, tell the person up front that the posts will wait for them in Tracee.
- `brand` with `action=get`: company, products, audience and voice. If it is empty, offer to learn it from the company's website with `brand action=learn url=<site>` before writing.
- `analytics` with `action=engagement days=30`: what got the most engagement lately, per network.
- `posts` with `action=list from=<today> status=["scheduled"]`: what is already planned, so the plan doesn't repeat it or crowd the same days.

## 2. Agree on the plan

Propose a compact table: day, channel, topic, angle, format (text, image, carousel, video). Base topics on the brand profile, recent winners and anything the person mentions (a launch, an event, an article). Ask for changes before writing. Keep it to what the person asked for; a typical week is 3–5 posts per channel.

## 3. Write and schedule

For each planned post:

1. Check the network's rules once per platform with `channels action=rules platforms=[...]` (length, media, settings).
2. Create it with `posts action=draft`: one variant per channel, each written natively for that network rather than copied. Add media the person gave you with `upload_files` or `media action=add url=<https URL>`.
3. Fix any `brandIssues` or `mediaWarnings` the draft returns.
4. Pick a time with `posts action=next_slot channel_ids=[...]` when the person didn't name one, then `posts action=schedule post_id scheduled_for`.

## 4. Wrap up

Summarize what was scheduled (day, time, channel, first line of each post) with each post's `app_url`. If posts are waiting for approval, say so and give the approval link from the result. A "yes" in the chat doesn't approve a post; the person approves it in Tracee.
