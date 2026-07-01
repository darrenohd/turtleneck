---
name: kill-criteria
description: Define in advance the conditions under which a feature would be sunset, before it is built. Use when specing any new build.
---

# kill-criteria

Product minimalism has no compiler to tell you a feature was unnecessary. The substitute is a kill criterion set before you build, so you can tell later whether the feature earned its place instead of keeping it out of habit or sunk cost.

## What a kill criterion is

A specific, measurable condition, defined up front, that would make you remove or stop investing in the feature. It names a metric, a threshold, and a date.

Weak: "we will revisit this later."
Strong: "if fewer than 15 percent of active accounts use this within 90 days of launch, we deprecate it."

## How to set one

1. Name the success metric the feature is supposed to move (see the metric-first skill).
2. Set the threshold below which the feature is not worth its maintenance.
3. Set the date by which the threshold must be met.
4. Name what happens if it is not met: deprecate, remove, or roll back.

## Why up front

Set after launch, kill criteria are rationalized to protect whatever was built. Set before, they are honest. Write them into the PRD next to the success metric, and put the check date on a calendar.

## Output

For each feature: metric, threshold, date, and the action if the threshold is missed.
