---
description: Start the ProjectManager team lead on any task. The lead plans it and routes each piece to the cheapest helper agent that can do it.
argument-hint: <task>
---

Run this task with the ProjectManager team:

$ARGUMENTS

- If you are already running as the `project-manager:lead` agent, follow the `project-manager` skill's playbook yourself.
- Otherwise, if you can start agents, hand the whole task, word for word, to the `project-manager:lead` agent, which runs on Opus and routes the pieces to the cheaper helpers. Relay its result to the user, and pass on any question it asks the user.
- If agents aren't available here (for example in a regular claude.ai chat), follow the `project-manager` skill's playbook yourself and tell the user that the cheaper helpers only run in Claude Code or Cowork.
