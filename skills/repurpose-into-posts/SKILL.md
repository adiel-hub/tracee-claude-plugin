---
name: repurpose-into-posts
description: Turn existing content (a blog post, release notes, a web page, a document, a talk transcript) into native social posts for each of the user's channels in Tracee, saved as drafts or scheduled. Use when the user shares a link or text and asks for posts, a thread, a LinkedIn version, or "turn this into social content".
---

# Repurpose content into social posts

Takes one source and produces one native post per channel in Tracee.

## 1. Read the source

- A URL: `web` with `action=read url=<URL>`.
- Text or a file in the chat: use it as given. Images and videos the person attached go into the library with `upload_files`, or `media action=add url=<https URL>` for ones on the web.
- Pick the 1–3 ideas that matter most to the brand's audience (`brand action=get`), not a summary of everything.

## 2. Write per channel

- `channels action=list` for the channels and their `channel_id`.
- `channels action=rules platforms=[...]` for each network's length and media rules.
- Write each version for its network: a hook in the first line, the network's tone and length (a LinkedIn post, an X thread through the variant's `thread`, a short Instagram caption with the picture leading), and the source link where the network rewards it.

## 3. Save

- `posts action=draft` with one variant per channel and `link_url` set to the source, so clicks are tracked per post.
- Fix the `brandIssues` and `mediaWarnings` it returns.
- Leave it as a draft unless the person asked to publish or schedule; then `posts action=schedule post_id scheduled_for` or `posts action=publish post_id`. Mention that approval may be required, as `channels action=list` shows under `publishing`.

Show the person each version and the post's `app_url`.
