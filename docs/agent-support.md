# Agent support

turtleneck is plain markdown with no dependencies, so it works with any assistant that can read a prompt. The commands live in `commands/` and the reusable skills in `skills/`.

## Claude Code

- Copy `commands/*.md` into `.claude/commands/` (project) or `~/.claude/commands/` (global). Each file becomes a slash command, for example `/turtleneck-review`.
- Copy the `skills/*` folders into `.claude/skills/` to make them invocable skills.

## Cursor

- Add a command file's contents to `.cursor/rules`, or paste it into the chat as context before sharing your draft.

## Windsurf

- Add a command file to your workspace rules, or reference it inline in Cascade.

## GitHub Copilot CLI and Chat

- Paste the relevant command file as the instruction before your draft.

## Any chat assistant (ChatGPT, Gemini, Claude, and others)

- Paste a command file as the system prompt or first message, then paste your PRD, spec, or roadmap. The command files are written to stand alone with no tool dependencies.

## Portability principle

Every command and skill file is self-contained prose. It names the ladder, the non-negotiables, and the expected output format directly, so it does not depend on any single tool's features. If your assistant can read text and follow instructions, turtleneck works.
