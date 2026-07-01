---
name: scope-cutting
description: Walk a draft feature or PRD down the decision ladder and cut it to the minimum that solves the validated problem. Use when a spec feels large or has grown adjacent scope.
---

# scope-cutting

Take a proposed feature or a whole draft and reduce it to the smallest thing that fully solves the validated problem, ruling out cheaper solutions along the way.

## Method

1. List every distinct piece of scope in the draft: each feature, option, flow, and requirement, separately.
2. Run each one down the decision ladder (docs/decision-ladder.md) and label where it lands, from kill at rung 1 to justified build at rung 7.
3. For anything that reaches rung 7, strip it further:
   - Is any part of it an adjacent nice-to-have that could be a separate, later decision? Cut it out.
   - Could the same outcome come from removing a step instead of adding one?
   - What is the one capability that, if delivered alone, solves most of the pain?

## The subtraction bias

Default to removing. When you are unsure whether a piece of scope earns its place, cut it and note it as a candidate to add back only if the validated problem is not solved without it. Adding back later is cheap. Removing later is not, because users come to depend on it.

## Output

- The minimum build: the short list of what actually ships.
- The cut list: what you removed, and the rung each item died on.
- The add-back watchlist: items you cut that might return only if usage proves them necessary.
