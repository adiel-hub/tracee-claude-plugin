# Tracee for Claude

Tracee is a social media and go-to-market workspace. This plugin connects Claude to your Tracee workspace and adds four ready-made workflows, so you can plan, write, schedule and publish posts on LinkedIn, X, Instagram, Facebook, TikTok, YouTube, Threads, Pinterest, Reddit and 50+ networks, answer comments and messages, and see which posts bring leads into your CRM, all from a conversation.

## What's inside

**Connector.** The plugin adds Tracee's remote MCP server, `https://traceeai.com/mcp/claude`. You sign in with your Tracee account (OAuth) the first time you use it. The server works only on the workspaces your account belongs to.

**Skills.**

| Skill | What it does |
| --- | --- |
| `plan-social-week` | Plans a week of posts from your brand profile, your channels and what worked recently, then drafts and schedules them. |
| `repurpose-into-posts` | Turns a blog post, release notes, a web page or a document into a native post for each of your channels. |
| `social-performance-report` | Reports what your posts did: engagement per network, and the CRM contacts, MQLs and cost per lead each post and ad campaign brought. |
| `answer-social-inbox` | Goes through comments and direct messages that need a reply, drafts answers in your brand's voice and sends the ones you approve. |

## Getting started

1. Create a Tracee account at [traceeai.com](https://traceeai.com) and connect at least one social account.
2. Install this plugin from Claude's plugin directory, or in Claude Code run `/plugin install tracee-social --marketplace adiel-hub/tracee-claude-plugin`. Then ask Claude something like "plan next week's LinkedIn and X posts" or "what did our posts bring in last month?".
3. Sign in to Tracee when Claude asks.

## Safety and approvals

- When your workspace requires approval for agent posts, nothing is published until a person approves it in Tracee.
- Deleting or taking down a post, and changing data in an app connected to Tracee, always wait for a person's approval.
- Claude can't approve its own requests or change your brand rules.

## Data and privacy

The plugin has no hooks, scripts or local code. It sends requests only to Tracee's MCP server at `traceeai.com`, with the content of the requests you make (for example a post's text or a report's date range). Tracee stores your posts, media and reports in your workspace, as described in the [privacy policy](https://traceeai.com/privacy).

Documentation: [traceeai.com/developers/mcp](https://traceeai.com/developers/mcp) · Support: support@traceeai.com
