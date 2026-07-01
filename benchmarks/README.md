# Benchmarks

Ponytail can benchmark itself against a clean oracle: run both versions, count the lines, run the tests. Product minimalism has no such oracle, so honesty demands that turtleneck not claim a hard percentage it cannot measure. What follows is the measurement approach, not a fabricated headline number.

## What to measure

Run turtleneck-review over a sample of your team's PRDs and record, per doc:

- Scope items proposed versus scope items that survived the ladder. The gap is the over-build the review caught.
- Share of surviving features that carried a success metric and a kill criterion before review versus after.
- Share of proposed features that died at rung 1 or 2 (no validated problem, or already solved).

Run turtleneck-debt over your shipped feature set and record:

- Removal candidates surfaced, and how many were confirmed once usage data was checked.

## Reporting honestly

Report what you measured on your own docs, with the sample size, not a borrowed number. A useful result looks like: "across 12 PRDs, 38 percent of proposed scope items landed at rung 6 or below, meaning they did not need a build." That is a claim you can stand behind.

## The one number that always holds

Regardless of sample, turtleneck targets 100 percent of shipped features carrying a defined success metric and a kill criterion before launch. That is a process compliance figure, not an effect size, and it is the one number the tool controls directly.

## Contributing a benchmark

If you run turtleneck across a real doc set, a short writeup with sample size and method is welcome as a PR into this folder.
