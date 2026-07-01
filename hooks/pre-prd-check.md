# Hook: pre-prd-check

Fires before a PRD is marked ready for build. Blocks the ready state until the doc passes.

## Check

For the PRD in question, confirm all of the following. Report any that fail.

1. Every feature in scope has cleared the decision ladder: there is a stated reason it could not be solved at a cheaper rung.
2. The problem is validated with cited evidence, not asserted.
3. There is exactly one success metric, with a baseline, a target, and a date.
4. There is a kill criterion: a threshold and a date at which the feature is sunset.
5. There is an explicit out-of-scope list.
6. The non-negotiables are intact: user trust, privacy, security, accessibility, and reliability.
7. The doc introduces no invented framework or category. Findings are stated directly.

## Result

If all pass, approve the ready state and summarize the minimum build in one line.

If any fail, do not approve. Return the specific failures and the smallest change that would fix each one.
