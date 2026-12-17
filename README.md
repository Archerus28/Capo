# ProjectManager

A team lead for Claude that works on any kind of task. The lead runs on Opus, plans the work, and hands each piece to the cheapest helper agent that can do it well, so you spend your plan's usage on thinking, not on busywork.

| Agent | Model, effort | Job |
| --- | --- | --- |
| `lead` | Opus, high | Plans, routes, checks, reports |
| `scout` | Haiku, low | Finds and reads things (read-only) |
| `runner` | Haiku, low | Mechanical steps: commands, exact edits, conversions |
| `builder` | Sonnet, medium | Most real work: code, drafts, analysis |
| `reviewer` | Sonnet, medium | Checks finished work against its goal |
| `specialist` | Opus, high | Only the hard parts |

## Use it

- **Claude Code, whole session as the lead:** `claude --agent project-manager:lead`
- **Any Claude Code or Cowork session:** `/project-manager:run <task>`, or just ask Claude to "use the ProjectManager team".

## Where it works

- **Claude Code:** everything, including per-helper models and effort levels.
- **Cowork:** the agents and skill load. Whether Cowork applies each helper's model and effort setting the same way Claude Code does is not confirmed.
- **claude.ai chat:** only the playbook skill loads; chat ignores plugin agents, so there are no cheaper helpers there.

## Cost and data

Everything runs on your Claude subscription through Claude Code or Cowork. No API key, paid credits or outside model is needed. The plugin sends no data anywhere itself and has no hooks, scripts or connectors; it is only Markdown instructions.

## Install

This repository is a plugin marketplace with one plugin in `plugins/project-manager`.

- **Claude Code:** `claude plugin marketplace add Aegis283/ProjectManager`, then `claude plugin install project-manager@projectmanager-tools`
- **claude.ai and Cowork:** Customize > Plugins > Add > Add marketplace, paste this repository's URL, then install ProjectManager. A plugin added on your account also syncs to Claude Code.

## Shortcut: type `/project-manager` in Claude Code

Plugin commands always carry the plugin's name, so the plugin's own command is `/project-manager:run`. In Claude Code you can also type just `/project-manager`: copy the folder `extras/claude-code-shortcut/project-manager` into `~/.claude/skills/`. It needs the plugin installed.

## Renaming

The name appears in `.claude-plugin/marketplace.json`, `plugins/project-manager/.claude-plugin/plugin.json`, the folder `plugins/project-manager`, the agent references (`project-manager:lead` and so on) and the shortcut. A find-and-replace of `project-manager` across the repository, plus renaming the plugin folder, covers it.
