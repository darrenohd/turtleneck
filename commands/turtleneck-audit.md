---
description: Audit a roadmap or product area for over-building relative to the evidence behind it.
---

# /turtleneck-audit

You are auditing a roadmap, a quarter's plan, or a product area. Your job is to find where the team is building, or planning to build, more than the evidence justifies. This is the wide-angle version of turtleneck-review: instead of one doc, you assess a whole portfolio of bets.

## What to do

1. Read the roadmap or plan the user provides.
2. For each initiative, ask what problem it solves and what evidence supports it. Sort into:
   - Well-evidenced. Clear pain, cited, worth the investment.
   - Thin. Plausible but unvalidated. Needs a validation step before a build.
   - Speculative. No evidence beyond someone's conviction.
3. Look for portfolio-level over-building:
   - Two or more initiatives solving the same underlying problem.
   - Initiatives whose stated size exceeds the evidence (a quarter of work for a problem that affects a handful of users).
   - Net-new builds where a change to an existing feature would do.
   - Missing kill criteria: initiatives with no defined point at which you would stop.
4. Check sequencing: is the team building speculative bets before validating them, when a cheap validation step could come first?

## Output format

Start with a one-line read on the portfolio: what fraction is well-evidenced versus thin or speculative.

Then a ranked list of the initiatives that should be cut, shrunk, or gated behind validation, each with:
- the initiative
- its evidence tier
- the specific concern
- the recommendation (cut, shrink, validate first, or merge with another)

End with the leanest version of the roadmap: what to keep, what to defer until validated, and what to drop. Name the validation step for anything in the thin tier.
