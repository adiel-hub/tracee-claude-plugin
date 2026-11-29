---
name: social-performance-report
description: Report how the user's social media is performing in Tracee — engagement per post and network, and the CRM contacts, MQLs, revenue and cost per lead brought by each post and ad campaign — with clear next steps. Use when the user asks what worked, for a weekly or monthly social report, or which posts and campaigns bring leads.
---

# Social performance report

Builds a short, factual report from Tracee's numbers. Never invent or estimate a number the tools didn't return.

## 1. Settle the period

Use the period the person names; default to the last 30 days. Every call below takes `days`.

## 2. Collect

- `analytics action=engagement days=<n>`: views, likes, comments and shares per post and per network, and followers per channel.
- `analytics action=performance days=<n>`: CRM contacts and MQLs per post and per ad campaign, spend, and cost per contact and per MQL.
- `analytics action=website days=<n>` if a website analytics tool is connected: visits and sources.
- `analytics action=revenue days=<n>` if a payment tool is connected: revenue by source, post and campaign.
- When a call says something isn't connected, note it in one line instead of guessing.

## 3. Write the report

1. Three headline numbers with the change against the previous period when the tools give it.
2. Top posts by leads first, then by engagement: what each was about, its network and its numbers.
3. Ad campaigns: spend, contacts, MQLs, cost per MQL.
4. What didn't work, briefly.
5. Two or three concrete next steps (topics, formats, networks or campaigns to do more or less of).

Keep it to one screen. Offer to draft the next posts from the winners (see the `plan-social-week` skill).
