# Hooks

Lifecycle checks that run turtleneck automatically at the moments where scope tends to creep in, rather than waiting for someone to remember to run a command. Each hook is a prompt you wire into your assistant or workflow tool. They are written as instructions, not code, so they port anywhere.

- [pre-prd-check](pre-prd-check.md): before a PRD is marked ready, confirm every feature has cleared the ladder and carries a metric and a kill criterion.
- [ticket-guard](ticket-guard.md): before a ticket is created, confirm it links to a validated problem and a success metric.

## Wiring them up

In Claude Code, reference a hook file from a `Stop` or `PreToolUse` hook, or invoke it as a step in a slash command. In other tools, add the hook's contents to the rule that governs doc or ticket creation. The point is that the check fires without anyone choosing to run it.
