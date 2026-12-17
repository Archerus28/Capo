---
description: Run a task with the Capo team. This session leads and routes each piece to the cheapest helper agent that can do it.
argument-hint: <task>
---

Run this task with the Capo team:

$ARGUMENTS

If no task was given above, ask the user what they want done and stop.

You are the lead. Follow the `capo:capo` skill's playbook yourself and dispatch pieces straight to the Capo helpers. Do not hand the task to `capo:capo-di-tutti-capi`: as a subagent it cannot start helpers, so the routing would silently collapse into one expensive agent doing everything.

If you cannot start agents here, do each piece yourself and tell the user the cheaper helpers only run in Claude Code or Cowork.
