# turtleneck

**A portable skill layer that teaches AI product assistants to scope like a PM who says no.**

> "Focus is about saying no."
> Steve Jobs

## The problem

AI coding agents over-engineer. They invent abstractions, add options nobody asked for, and write five files where one would do. That is why [ponytail](https://github.com/DietrichGebert/ponytail) exists: it makes coding agents favor minimal, necessary code.

AI product assistants have the exact same failure mode, one level up. Ask a model to draft a PRD and it will invent frameworks, pad the scope, spec adjacent features you never requested, and treat every stray request as a build. The default instinct of a language model is to add.

turtleneck is the product-management counterpart to ponytail. It sits in front of any AI assistant that drafts PRDs, specs, tickets, or roadmaps and makes it scope the way a disciplined PM does: validate the problem, exhaust the cheap ways to solve it, and build the smallest thing that works, or build nothing at all.

Named for the black turtleneck, and for the man who wore it. Jobs killed more products than most companies ever ship. That is the point.

## The belief

Ponytail: the best code is the code you never wrote.

turtleneck: **the best feature is the one you never build.**

Adding is easy and feels productive, so models default to it. Subtracting takes judgment. turtleneck supplies the judgment.

## The decision ladder

Before any new scope gets written into a doc, the assistant must fail its way down this ladder. Scope is only justified when every rung above it has been ruled out in writing.

1. **Does this problem need solving at all?** Is there cited evidence of the pain, or is it a hypothesis dressed up as a requirement?
2. **Is it already solved today?** By an existing feature, or a workflow the user has not found.
3. **Can it be solved with no product change?** Documentation, a support response, onboarding, a changed default.
4. **Can an existing integration or tool cover it?**
5. **Can it be manual or concierge first?** Solve it by hand to validate demand before building anything.
6. **Can it be one small change?** A setting, a default, a line of copy, or removing a step rather than adding one.
7. **Only then, spec the minimum.** The smallest feature that solves the validated problem, and nothing adjacent to it.

See [docs/decision-ladder.md](docs/decision-ladder.md) for how to apply each rung.

## What turtleneck never cuts

Ponytail cuts code but never cuts validation, security, or accessibility. turtleneck cuts scope but never cuts the things that protect the user:

- User trust and honest messaging
- Data privacy and security
- Accessibility
- Core reliability of what already ships

Minimalism is a discipline about what you build. It is never an excuse to cut corners on the things that keep users safe.

## Commands

Three commands, mirroring ponytail's review, audit, and debt tooling.

### /turtleneck-review

Point it at a PRD or spec draft. It flags scope bloat, unvalidated assumptions, invented frameworks, and any feature that fails the ladder, before the doc ships. See [commands/turtleneck-review.md](commands/turtleneck-review.md).

### /turtleneck-audit

Point it at a roadmap or product area. It surfaces where you are over-building relative to the evidence you actually have. See [commands/turtleneck-audit.md](commands/turtleneck-audit.md).

### /turtleneck-debt

The analog of ponytail's tech-debt command. It finds product debt: features nobody uses, flows that should be sunset, complexity that has earned its removal. Dead code, but for product. See [commands/turtleneck-debt.md](commands/turtleneck-debt.md).

## Skills

Reusable modules the commands draw on, usable on their own:

- [problem-validation](skills/problem-validation/SKILL.md): is the pain real and cited?
- [scope-cutting](skills/scope-cutting/SKILL.md): walk a draft down the ladder.
- [kill-criteria](skills/kill-criteria/SKILL.md): define in advance what would make you sunset this.
- [metric-first](skills/metric-first/SKILL.md): no feature without a defined success metric.
- [prd-minimalism](skills/prd-minimalism/SKILL.md): the shortest PRD that fully specifies the work.

## Install

turtleneck is plain markdown, so it drops into any assistant.

**Claude Code:** copy `commands/` into `.claude/commands/` and `skills/` into `.claude/skills/` in your repo or home directory.

**Cursor, Windsurf, Copilot, and others:** paste the contents of any command or skill file into your rules or custom-instructions field, or reference the file directly.

**Any chat assistant:** paste a command file as the system prompt before you share your draft.

See [docs/agent-support.md](docs/agent-support.md) for per-tool setup.

## The honest caveat

Code minimalism has a clean oracle: the compiler and the test suite tell you whether less code still works. Product minimalism has no such oracle. "Did we need this feature" is only answerable after you ship. So turtleneck leans harder than ponytail on two things: kill criteria defined up front, and a usage check after launch. That is where the real work lives, and it is why the [kill-criteria](skills/kill-criteria/SKILL.md) and [metric-first](skills/metric-first/SKILL.md) skills carry more weight here than their coding equivalents would.

## Credit

turtleneck is a direct homage to [ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert. Same idea, aimed at product instead of code.

## License

MIT. See [LICENSE](LICENSE).
