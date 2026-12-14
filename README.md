# SuprSend plugin for Claude

The official SuprSend plugin for Claude: chat on the web, desktop, and mobile, Cowork, and Claude Code. It connects Claude to the **hosted SuprSend MCP server** and adds a skill that tells Claude how to use it. Claude can then work with your SuprSend account: users and their preferences, tenants, objects, subscriber lists, workflows, templates, events, and delivery data.

For VS Code, GitHub Copilot, Cursor, ChatGPT and Codex, Kiro, and the other Agent Plugins clients, use the repository **suprsend/agent-plugin** on GitHub.

## What you get

| Part           | What it does |
| -------------- | ------------ |
| **MCP server** | Hosted by SuprSend: tools for users, objects, tenants, lists, preferences, events, schemas, workflows, templates, translations, messages, and delivery data (read-only SQL). Nothing runs on your computer. |
| **Skill**      | Named **suprsend**: when to use which tool, how to check workflow JSON, template content, and SQL before saving, and which tools send real notifications. Plain text: it runs no code and loads no instructions from the server. |

You need no API key: you sign in with your SuprSend account (OAuth). Admins get every tool; members get the read-only tools. Claude sees only the workspaces that your account can open.

## What the tools can change

Admins get tools that change your SuprSend account, and Claude asks you before it runs one. In plain words, the server's tools can:

- **Send.** Trigger a workflow, track an event, send a broadcast to a whole list, or send a test of a template or a workflow. These send real notifications to real people.
- **Publish.** Make the draft of a workflow, a template, a schema, the translations, or the preference categories live. What is live is what your users get.
- **Delete.** Archive a workflow or a template (the tools cannot bring it back), delete a translation file, remove users from a list, remove subscribers from an object, delete properties and channels from a user or an object, reset a user's preferences, and cancel workflow runs and broadcasts that have not finished.
- **Create and update.** Create and update users, objects, tenants, lists, events, schemas, and preferences; replace all members of a list; switch a workflow or a list sync on or off; add a delivery vendor or replace its configuration, and change which vendor carries your traffic.
- **Make a file public.** Host an image or a PDF on the SuprSend CDN, where anyone with the link can open it.

The tools make no payment. They do not change who can sign in to your SuprSend account or what role a person has. Members get none of these tools, only the read-only ones.

## Set up

### Claude on the web, desktop, or mobile, and Cowork

1. Open **Customize → Plugins → Add → Add marketplace**, and enter **suprsend/claude-plugin**.
2. Add the **suprsend** plugin.
3. Open the plugin's **Connectors** tab, and connect **suprsend**. Sign in with your SuprSend account.

On Team and Enterprise plans, an owner may need to allow the connector first.

### Claude Code

1. Open the plugin manager, and add the marketplace **suprsend/claude-plugin**.
2. Add the **suprsend** plugin from that marketplace.
3. Open the list of MCP servers, select **suprsend**, and choose **Authenticate**. You sign in once.

A plugin that you add on the Claude website also appears in Claude Code as a synced plugin.

## Examples

Things you can ask Claude:

- List my SuprSend workspaces.
- Why did user u_42 not get the "order-confirmed" email yesterday?
- How many emails did we send per day last week, in production?
- Opt user u_42 out of the newsletter category and stop SMS for them.
- Make the static list beta-testers exactly the users in this CSV.
- Create a workflow that sends the "welcome" email when the event USER_SIGNUP comes in.

## Limit the scope

You can limit a connection to one workspace or to some groups of tools. For that, connect the server with a custom address instead of the plugin's default. The SuprSend documentation for the MCP server shows the forms of that address.

## Security

Do not report a vulnerability in a public issue. Use **Report a vulnerability** on the **Security** tab of this repository: the report is private. We answer within 48 hours.

- You sign in with your SuprSend account (OAuth 2.1). To revoke access, disconnect the connector (chat, Cowork) or clear the login for the server (Claude Code).
- The server acts with your account and role. Members get only the read-only tools, and every tool reaches only the workspaces that your account can open.
- Tools that change data or send notifications are marked as such, so Claude asks you before it runs them.
- The skill is text only. It runs no code, makes no calls, and loads no instructions from the server.

## Support

- Docs and support: see the links on the plugin's listing, or the SuprSend website.
- Security: see [Security](#security)

## Moving from the old Claude Code plugin

This repository replaces **suprsend/claude-code-plugin**. The old marketplace forwards to this plugin, so an update of the old marketplace moves you here. For a clean setup, remove the old marketplace and add **suprsend/claude-plugin**.

## License

[MIT](LICENSE)
