# SuprSend plugin for Claude

The official [SuprSend](https://suprsend.com) plugin for Claude: chat on the web, desktop, and mobile, Cowork, and Claude Code. It connects Claude to the **hosted SuprSend MCP server** and adds a skill that tells Claude how to use it. Claude can then work with your SuprSend account: users and their preferences, tenants, objects, subscriber lists, workflows, templates, events, and delivery data.

For VS Code, GitHub Copilot, Cursor, ChatGPT and Codex, Kiro, and the other [Agent Plugins](https://agent-plugins.org) clients, use [`suprsend/agent-plugin`](https://github.com/suprsend/agent-plugin).

## What you get

| Part           | What it does                                                                                                                                                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MCP server** | `https://mcp.suprsend.com/mcp`, hosted by SuprSend: tools for users, objects, tenants, lists, preferences, events, schemas, workflows, templates, translations, messages, and delivery data (read-only SQL). Nothing runs on your computer. |
| **Skill**      | `suprsend`: when to use which tool, how to check workflow JSON, template content, and SQL before saving, and which tools send real notifications. Plain text: it runs no code and loads no instructions from the server.                    |

You need no API key: you sign in with your SuprSend account (OAuth). Admins get every tool; members get the read-only tools. Claude sees only the workspaces that your account can open.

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

How the plugin handles access:

- The plugin holds no credentials. `.mcp.json` has only the server URL, `https://mcp.suprsend.com/mcp`.
- You sign in with your SuprSend account (OAuth 2.1). Claude stores and renews the login. To revoke it, disconnect the connector (chat, Cowork) or clear the login in `/mcp` (Claude Code).
- The server acts with your account and role. Members get only the read-only tools, and every tool reaches only the workspaces that your account can open.
- Tools that change data or send notifications are marked as such, so Claude asks you before it runs them.
- The skill is text only. It runs no code, makes no calls, and loads no instructions from the server.

## Support

- Docs: https://docs.suprsend.com
- Email: support@suprsend.com
- Security: see [Security](#security)

## Moving from `suprsend/claude-code-plugin`

This repo replaces [`suprsend/claude-code-plugin`](https://github.com/suprsend/claude-code-plugin). The old marketplace forwards to this plugin, so `/plugin marketplace update suprsend-marketplace` moves you here. For a clean setup, remove the old marketplace and add `suprsend/claude-plugin`.

## Maintaining this plugin

[`suprsend/agent-plugin`](https://github.com/suprsend/agent-plugin) is the same plugin in the Agent Plugins format for other clients. Keep the two in step: `skills/suprsend/SKILL.md` is the same file in both repos.

The Claude plugin directory checks the text of every file. Only this README and the license may hold install steps, shell commands, package manager names, names of settings or credentials files, web addresses, and email addresses. So:

- **Ship only** `.claude-plugin/` (the manifests and the icon), `.mcp.json`, `skills/`, `.gitignore`, this README, and the license. No other notes files, CI workflows, scripts, build files, hooks, or agent instruction files: the directory refuses or flags them. Keep your own notes and agent files out of git with your clone's local exclude file, `.git/info/exclude`.
- **`.mcp.json`** has only the server URL. No auth fields: Claude finds OAuth itself. No variables in the URL: chat ignores such a server. No `bin/` folder and no stdio server: both break the plugin in chat on claude.ai and in Cowork.
- **The skill** names only tools that the production server has. When the server renames or removes one, change the skill in both repos. The skill holds no web addresses, email addresses, file names, commands, or character codes, and its links are plain. It does not tell Claude to load and follow the server's skills (`skill://` resources or `docs_get_skill`), and it does not copy them: the server's own instructions point Claude to them.
- **Version:** raise `version` in `.claude-plugin/plugin.json` for every change that users must get. Claude updates a plugin only when its version changes. `marketplace.json` has no version.
- **Before you push,** run `claude plugin validate . --profile directory`. It runs only part of the directory's checks.
- Never add AI attribution to commits or pull requests.

## License

[MIT](LICENSE)
