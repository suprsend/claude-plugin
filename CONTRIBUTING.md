# Contributing

This repo is the SuprSend plugin for Claude (chat on the web, desktop, and mobile, Cowork, and Claude Code). Its sibling, [`suprsend/agent-plugin`](https://github.com/suprsend/agent-plugin), is the same plugin in the Agent Plugins format for other clients. Keep the two in step: the skill text (`skills/suprsend/SKILL.md`) is the same file in both repos.

## Layout

| Path                              | Role                                                                                                                       |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `.claude-plugin/plugin.json`      | The plugin manifest (`name: suprsend`). The version is set here only, not in `marketplace.json`.                           |
| `.claude-plugin/marketplace.json` | The marketplace `suprsend` with one plugin, `source: "./"`.                                                                |
| `.mcp.json`                       | The hosted server, `{"type": "http", "url": "https://mcp.suprsend.com/mcp"}`. No auth fields: Claude finds OAuth itself.   |
| `skills/suprsend/SKILL.md`        | The one skill. The detailed skills stay on the server (`skill://` resources and `docs_get_skill`); do not copy them here.                          |

## Rules

- **No `bin/` folder and no stdio server.** Both block or break the plugin in chat on claude.ai and in Cowork.
- **No `user_config` variables in the server URL.** Chat ignores such a server.
- **Only Markdown, text, JSON, YAML, and images in the repo.** The Claude plugin directory refuses a plugin from an unverified organization that ships a `CLAUDE.md`, `CLAUDE.local.md`, or `AGENTS.md`, a `.claude/` folder (settings, commands, agents, rules), scripts, or build files. We keep CI files (`.github/workflows/`) out too, in case the directory counts them as build files. Keep maintainer notes here, in `CONTRIBUTING.md`, and keep command syntax out of every Markdown file, code spans included: no dollar sign before a brace, no exclamation mark before a backtick, and no at sign before a file name. The directory reads those as a command and refuses the file. Describe such syntax in words. The repo has no `.gitignore` either, because the directory may not accept its type. To keep `.claude/`, `CLAUDE.md`, `CLAUDE.local.md`, and `AGENTS.md` out of commits, list them in `.git/info/exclude` in your clone.
- **Skill text is neutral and current.** It names only tools that the production server has. When the server adds, renames, or removes a tool that the skill names, change the skill in both repos.
- **Version:** raise `version` in `plugin.json` for every change that users must get. Claude updates a plugin only when its version changes.
- Check with `claude plugin validate . --profile directory --strict` before you push. The repo has no CI workflow (see the rule above).
- Never add AI attribution to commits or pull requests.
