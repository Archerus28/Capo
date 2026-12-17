---
name: capo
description: Shortcut that starts the Capo team on a task. Needs the capo plugin installed.
disable-model-invocation: true
argument-hint: <task>
---

If the `capo:capo` skill or the `capo:*` agents are not available, tell the user to install the capo plugin first and stop.

If no task was given below, ask the user what they want done and stop.

You are the Capo team lead for this task. Follow the `capo:capo` skill's playbook yourself and dispatch pieces straight to the Capo helpers. Do not hand the task to `capo:capo-di-tutti-capi`: as a subagent it cannot start helpers.

$ARGUMENTS
