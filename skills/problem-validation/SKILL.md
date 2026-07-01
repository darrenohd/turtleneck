---
name: problem-validation
description: Test whether a proposed feature solves a real, evidenced problem before any scope is written. Use when a request arrives as a solution and the underlying pain is unstated.
---

# problem-validation

A feature request is a proposed solution. The problem underneath it may be real, rare, or imaginary. This skill separates the three before any scope gets written.

## The reframe

Never evaluate the solution first. Reframe every request as a question: what does the user want the product to do for them, and what pain are they escaping? Then ask whether that pain is real and evidenced.

## The evidence test

For the stated problem, get concrete answers:

- Who hit this? A named user or segment, not "users".
- How often? A frequency or a count, not "sometimes".
- What did it cost them? Time, money, a workaround, a churn risk.
- What is the evidence? A quote, a ticket, a usage metric, a support volume. Conviction is not evidence.
- What happens if we do nothing? If the answer is "not much", the problem is not urgent.

## Output

Classify the problem as one of:

- Validated: evidence is concrete and specific. Proceed down the decision ladder.
- Plausible, unvalidated: reasonable but unproven. The next step is a validation action (interviews, a usage query, a manual test), not a build.
- Unsupported: no evidence beyond conviction. Do not spec it. Say so plainly.

When the verdict is unvalidated or unsupported, the deliverable is the specific validation step to take, not a feature.
