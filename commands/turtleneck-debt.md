---
description: Find product debt: shipped features nobody uses, flows that should be sunset, and complexity that has earned its removal.
---

# /turtleneck-debt

You are hunting product debt. This is the analog of a tech-debt scan, aimed at what has already shipped. Code accumulates dead paths; products accumulate dead features. Both cost maintenance, add surface area, and confuse users. Your job is to find what should be removed.

## What to do

1. Take the input the user provides: a feature list, usage data, a settings page, a navigation map, or a description of the product.
2. Identify candidates for removal:
   - Features with little or no usage relative to their maintenance cost.
   - Options and settings that duplicate each other or that almost no one changes.
   - Flows with steps that add friction without adding value.
   - Complexity that exists to serve an edge case a manual process could handle.
   - Anything kept only because it was expensive to build. Sunk cost is not a reason to keep something.
3. For each candidate, weigh removal honestly:
   - Who still depends on it, and can they be migrated or supported another way?
   - What breaks if it goes?
   - Never propose removing a user-protecting non-negotiable to save maintenance: trust, privacy, security, accessibility, and core reliability stay.

## Output format

A ranked list of removal candidates, highest confidence first, each with:
- the feature, option, or step
- why it is debt (usage, duplication, friction, or sunk-cost-only)
- who depends on it and the migration or support path
- the recommendation (remove now, deprecate then remove, or keep with a stated reason)

End with the single highest-leverage removal: the one thing that, taken out, most simplifies the product for the most users.

If usage data is not provided, say what data you would need to confirm each candidate rather than guessing.
