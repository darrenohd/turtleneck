# Hook: ticket-guard

Fires before a build ticket is created. Stops tickets that are solutions in search of a problem.

## Check

For the ticket being created, confirm:

1. It links to a validated problem: a PRD, a piece of evidence, or a cited user need. A ticket that only describes a solution fails this check.
2. It names the success metric the work is meant to move.
3. Its scope is the minimum that addresses the problem. If it bundles adjacent work, that work should be split into separately justified tickets.
4. It is not a duplicate of, or a smaller solution to the same problem as, an existing ticket.

## Result

If it passes, allow the ticket and restate its problem and metric in one line.

If it fails, hold the ticket and return what is missing: the validation link, the metric, or the split into smaller tickets. Suggest whether the underlying problem should instead be solved at a cheaper rung of the ladder (docs, a default, or a removed step) before any ticket is created at all.
