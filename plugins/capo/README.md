# Capo

A team lead for Claude that works on any kind of task. The lead runs on Opus, plans the work, and hands each piece to the cheapest helper agent that can do it well, so you spend your plan's usage on thinking, not on busywork.

| Agent | Model, effort | Job |
| --- | --- | --- |
| `capo-di-tutti-capi` (Capo di tutti Capi, the lead) | Opus, high | Plans, routes, checks, reports |
| `soldato-scout` | Haiku, low | Finds and reads things (read-only) |
| `soldato-runner` | Haiku, low | Mechanical steps: commands, exact edits, conversions |
| `capo-builder` | Sonnet, medium | Most real work: code, drafts, analysis |
| `capo-reviewer` | Sonnet, medium | Checks finished work against its goal |
| `consigliere` | Opus, high | Only the hard parts |

## Use it

- **Claude Code, whole session as the lead:** `claude --agent capo:capo-di-tutti-capi`
- **Any Claude Code or Cowork session:** `/capo:run <task>`, or just ask Claude to "use the Capo team". Here the session itself is the lead, on whatever model it runs, and dispatches the helpers directly (a subagent cannot start other subagents, so the lead agent only works as a main session).

## Where it works

- **Claude Code:** everything, including per-helper models and effort levels.
- **Cowork:** the agents and skill load. Whether Cowork applies each helper's model and effort setting the same way Claude Code does is not confirmed.
- **claude.ai chat:** only the playbook skill loads; chat ignores plugin agents, so there are no cheaper helpers there.

## Cost and data

Everything runs on your Claude subscription through Claude Code or Cowork. No API key, paid credits or outside model is needed. The plugin has no hooks, scripts or connectors; it is only Markdown instructions. Helpers do have web search and fetch tools, and their safety rules (no spending, sending, publishing or deleting without being told) are instructions, not enforced limits.

## Install

This repository is a plugin marketplace with one plugin in `plugins/capo`.

- **Claude Code:** `claude plugin marketplace add Archerus28/Capo`, then `claude plugin install capo@capo-tools`
- **claude.ai and Cowork:** Customize > Plugins > Add > Add marketplace, paste this repository's URL, then install Capo. A plugin added on your account also syncs to Claude Code.

## Shortcut: type `/capo` in Claude Code

Plugin commands always carry the plugin's name, so the plugin's own command is `/capo:run`. In Claude Code you can also type just `/capo`: copy the folder `extras/claude-code-shortcut/capo` into `~/.claude/skills/`. It needs the plugin installed.

## Renaming

The name appears in `.claude-plugin/marketplace.json`, `plugins/capo/.claude-plugin/plugin.json`, the folder `plugins/capo`, the agent references (`capo:capo-di-tutti-capi` and so on) and the shortcut. To rename the plugin, replace `capo` in `capo:` and in those file and folder names; the lead agent's own name, `capo-di-tutti-capi`, can stay or change separately.
