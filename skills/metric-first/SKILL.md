---
name: metric-first
description: Require a defined success metric before any feature is specced. Use when a draft describes what to build but not how you will know it worked.
---

# metric-first

No feature without a metric. If you cannot say what number the feature is supposed to move, you cannot tell whether it worked, and you cannot later tell whether to kill it. A feature with no metric is a guess with a deadline.

## The rule

Before a build is justified, name:

- The metric it is meant to move, stated as a single number.
- The current baseline of that number.
- The expected change, and by when.

## Good and bad metrics

Good metrics are behavioral and specific: task completion rate, time to a defined outcome, repeat usage within a window, reduction in support volume for a topic.

Bad metrics are vanity or unfalsifiable: "engagement", "delight", "it will feel better". If the metric cannot go down as well as up, it is not a metric.

## One metric, not five

Pick the single metric that most directly reflects the validated problem being solved. A feature justified by five metrics is usually justified by none, because you can always claim victory on one of them.

## Output

For each feature: the one success metric, its baseline, the target, and the date. This pairs directly with the kill-criteria skill, which sets the threshold below which the same metric triggers removal.
