# SuprSend plugin for Claude

The official [SuprSend](https://suprsend.com) plugin for Claude: chat on the web, desktop, and mobile, Cowork, and Claude Code. It connects Claude to the **hosted SuprSend MCP server** and adds a skill that tells Claude how to use it. Claude can then work with your SuprSend account: users and their preferences, tenants, objects, subscriber lists, workflows, templates, events, and delivery data.

For VS Code, GitHub Copilot, Cursor, ChatGPT and Codex, Kiro, and the other [Agent Plugins](https://agent-plugins.org) clients, use [`suprsend/agent-plugin`](https://github.com/suprsend/agent-plugin).

## What you get

| Part           | What it does                                                                                                                                                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MCP server** | `https://mcp.suprsend.com/mcp`, hosted by SuprSend: tools for users, objects, tenants, lists, preferences, events, schemas, workflows, templates, translations, messages, and delivery data (read-only SQL). Nothing runs on your computer. |
| **Skill**      | `suprsend`: when to use which tool, how to check workflow JSON, template content, and SQL before saving, and which tools send real notifications. Plain text: it runs no code and loads no instructions from the server.                    |

You need no API key: you sign in with your SuprSend account (OAuth). Admins get every tool; members get the read-only tools. Claude sees only the workspaces that your account can open.

## What the tools can change

Admins get tools that change your SuprSend account, and Claude asks you before it runs one. In plain words, the server's tools can:

- **Send.** Trigger a workflow, track an event, send a broadcast to a whole list, or send a test of a template or a workflow. These send real notifications to real people.
- **Publish.** Make the draft of a workflow, a template, a schema, the translations, or the preference categories live. What is live is what your users get.
- **Delete.** Archive a workflow or a template (the tools cannot bring it back), delete a translation file, remove users from a list, remove subscribers from an object, delete properties and channels from a user or an object, reset a user's preferences, and cancel workflow runs and broadcasts that have not finished.
- **Create and update.** Create and update users, objects, tenants, lists, events, schemas, and preferences; replace all members of a list; switch a workflow or a list sync on or off; add a delivery vendor or replace its configuration, and change which vendor carries your traffic.
- **Make a file public.** Host an image or a PDF on the SuprSend CDN, where anyone with the link can open it.

The tools make no payment. They do not change who can sign in to your SuprSend account or what role a person has. Members get none of these tools, only the read-only ones.

## Install

### Claude on the web, desktop, or mobile, and Cowork

1. Open **Customize → Plugins → Add → Add marketplace**, and enter `suprsend/claude-plugin`.
2. Install the **suprsend** plugin.
3. Open the plugin's **Connectors** tab, and connect **suprsend**. Sign in with your SuprSend account.

On Team and Enterprise plans, an owner may need to allow the connector first.

### Claude Code

```
/plugin marketplace add suprsend/claude-plugin
/plugin install suprsend@suprsend
```

Then sign in once: run `/mcp`, select **suprsend**, and choose **Authenticate**. A plugin that you install on claude.ai also appears in Claude Code as a synced plugin.

## Examples

```
List my SuprSend workspaces.
Why did user u_42 not get the "order-confirmed" email yesterday?
How many emails did we send per day last week, in production?
Opt user u_42 out of the newsletter category and stop SMS for them.
Make the static list beta-testers exactly the users in this CSV.
Create a workflow that sends the "welcome" email when the event USER_SIGNUP comes in.
```

## Limit the scope

To fix one workspace or a set of tools, connect a custom URL instead of the plugin's default:

- `https://mcp.suprsend.com/mcp/staging`: only the `staging` workspace.
- `https://mcp.suprsend.com/mcp?tools=users_*,lists_*`: only these tool groups.

## Security

Do not report a vulnerability in a public issue. Email [security@suprsend.com](mailto:security@suprsend.com) with the details. We answer within 48 hours.

- You sign in with your SuprSend account (OAuth 2.1). To revoke access, disconnect the connector (chat, Cowork) or clear the login in `/mcp` (Claude Code).
- The server acts with your account and role. Members get only the read-only tools, and every tool reaches only the workspaces that your account can open.
- Tools that change data or send notifications are marked as such, so Claude asks you before it runs them.
- The skill is text only. It runs no code, makes no calls, and loads no instructions from the server.

## Support

- Docs: https://docs.suprsend.com
- Email: support@suprsend.com
- Security: see [Security](#security)

## Moving from `suprsend/claude-code-plugin`

This repo replaces [`suprsend/claude-code-plugin`](https://github.com/suprsend/claude-code-plugin). The old marketplace forwards to this plugin, so `/plugin marketplace update suprsend-marketplace` moves you here. For a clean setup, remove the old marketplace and add `suprsend/claude-plugin`.

## License

[MIT](LICENSE)
