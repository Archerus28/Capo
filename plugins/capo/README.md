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
- **Any Claude Code or Cowork session:** `/capo:run <task>`, or just ask Claude to "use the Capo team".

## Where it works

- **Claude Code:** everything, including per-helper models and effort levels.
- **Cowork:** the agents and skill load. Whether Cowork applies each helper's model and effort setting the same way Claude Code does is not confirmed.
- **claude.ai chat:** only the playbook skill loads; chat ignores plugin agents, so there are no cheaper helpers there.

## Cost and data

Everything runs on your Claude subscription through Claude Code or Cowork. No API key, paid credits or outside model is needed. The plugin sends no data anywhere itself and has no hooks, scripts or connectors; it is only Markdown instructions.

## Install

- **Claude Code:** `claude plugin marketplace add Archerus28/Capo`, then `claude plugin install capo@capo-tools`, or in one step: `/plugin install capo --marketplace Archerus28/Capo`
- **claude.ai and Cowork:** Customize > Plugins > Add > Add marketplace, paste the repository's URL, then install Capo.
