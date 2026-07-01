# The decision ladder

Scope is only justified once every rung above it has been ruled out, in writing. Work top to bottom. Stop at the first rung that solves the problem.

## 1. Does this problem need solving at all?

The YAGNI rung. Ask for the evidence, not the idea. A feature request is a proposed solution; the problem underneath it may be small, rare, or imaginary.

- Who hit this, how often, and what did it cost them?
- Is there a quote, a ticket, a metric, or a usage number, or only a hunch?
- If we did nothing, what actually happens?

If the pain cannot be stated with evidence, stop here. The output is a question to go validate, not a spec.

## 2. Is it already solved today?

- Does an existing feature cover this, even awkwardly?
- Is the real problem that users cannot find or understand the existing feature? If so the fix is discovery or copy, not a new build.

## 3. Can it be solved with no product change?

- A documentation page or a support macro.
- A change to onboarding or an empty state.
- A changed default so the desired behavior is automatic.

Non-product fixes ship in hours and carry no maintenance cost. Exhaust them first.

## 4. Can an existing integration or tool cover it?

- Does something you already pay for do this?
- Can a no-code or off-the-shelf tool cover it well enough for now?

## 5. Can it be manual or concierge first?

- Solve it by hand for the next ten users. If demand is real you will feel it, and you will have learned the shape of the solution before writing any code.
- This is the cheapest possible validation of a real build.

## 6. Can it be one small change?

- A setting or toggle.
- A new default value.
- A line of copy.
- Removing a step rather than adding a feature. Subtraction from the existing flow counts here and is usually the best outcome.

## 7. Only then, spec the minimum

You have earned a build. Now keep it minimal:

- Spec only what solves the validated problem. Cut every adjacent nice-to-have into a later, separately justified decision.
- Attach a success metric (see the metric-first skill).
- Attach a kill criterion (see the kill-criteria skill).
- Write the shortest PRD that fully specifies the work (see the prd-minimalism skill).

## Applying the ladder to an existing draft

When reviewing a doc rather than starting fresh, run each proposed feature down the ladder independently and label where it lands: kill, non-product fix, one small change, or justified build. Most drafts have at least one item that dies at rung 1 or 2.
