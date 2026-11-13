# GOALS.md

GOALS.md turns the wants in the proposal into checks. It keeps the project honest: when someone claims progress, this is where the claim is tested. It is the rubric for the project's whole life, and each checkpoint in ROADMAP picks the goals it runs.

## What is it

Point anything a [NO] line rules out to its home, or push back when it has none.

- [YES]   the goals of each kind with how each is checked.
- [YES]   the last result of each check with its date.
- [YES]   give each goal an ID in the format of the skill's *IDs* table so ROADMAP can point to it.
- [YES]   open with a Summary, an ASCII tree in a code block of every goal by kind with its status and a short description.
- [YES]   write under each label what the goal needs in whatever form fits.
- [YES]   write the formula of every number in a code block with its sample and unit beside it.
- [YES]   say where and when each number was measured.
- [YES]   link a goal to the features and guidelines it checks and to the issue or TODO item that holds what is open.
- [NO]    anything vague.
- [NO]    a feature the project will not build, which FEATURES lists under *Not planned*.
- [NO]    how anything works, which `specs/` holds.
- [NO]    which checkpoint runs a goal and its result there, which ROADMAP holds.
- [NO]    an objective with no acceptance test.
- [NO]    a threshold with no limit.
- [NO]    a number with no formula.
- [NO]    a comparison with nothing to compare against.
- [NO]    a constraint nobody could check.
- [NO]    a "met" with no dated measurement or report from the user.
- [NO]    a link to ROADMAP or PROPOSAL, since ROADMAP links here and the want is named in words.
- [WHEN]  a number is not known: leave it open.
- [WHEN]  a measure has a value: show it in the Summary in place of a status.

## Goal

- [YES]   a check that a want in PROPOSAL is met, such as *a resumed session still knows its plan*.
- [NO]    a rule such as *commit in small steps*, which AGENTS.md holds.
- [NO]    the commitment a design must meet, which DESIGNS holds.
- [MAYBE] a constraint that checks a DESIGNS guideline, when a script can tell it broke.

## The six kinds

A project uses the kinds it needs and leaves out the rest.

```
a goal
├── passes or fails
│   ├── a result to reach ············· Objective
│   ├── a limit never crossed ········· Threshold
│   └── a condition that always holds · Constraint
└── a number tracked over time
    ├── watched as the work goes on ··· Measure
    ├── scored on a fixed problem set · Benchmark
    └── set against another tool ······ Comparison
```

A comparison sits between the two, since it may set a target and fail it.

### Objective

An objective is a result the project must reach. It passes or fails by its acceptance test, such as a headless run from one command.

### Measure

A measure is something watched while the work goes on. It has no pass or fail, such as how full the window gets during long work.

### Benchmark

A benchmark scores the project on a fixed problem set. Its score is tracked over time, such as the score on a public set of coding tasks.

### Comparison

A comparison runs the same work with this project and with another tool. It may set a target, and it fails when the project misses that target.

### Threshold

A threshold is a limit the product must never cross. It fails the moment it is crossed, such as a package over 100 MB.

### Constraint

A constraint is a condition the product must always meet, checked on the product itself and not on how the work was done. It has no number and fails the moment it no longer holds, such as an app that must run with no network.

## When to check

Every goal stands all the time, but its check runs only at a moment that calls for it. Each checkpoint names the goals it runs in its exit criteria, and one goal may run in many checkpoints. A release runs every goal that can run. A small change runs no goal check, because the rules it touched are checked where they live.

## You have it when

- Every goal sits under its kind.
- Every objective has an acceptance test.
- Every threshold has a limit.
- Every measure, benchmark and comparison has a formula.
- Every comparison names what it is compared against.
- Every "met" has a measurement or the user's report, with its date.
- ROADMAP can point its exit criteria to these IDs.

## Skeleton

````markdown
# Goals

<where and how the goals are checked>

## Summary

```
Goals
└── Objectives
    └── ⬜ O1: <name> — <a short description>
```

## Goals

### Objectives

#### O1: <one sentence name>

<short description>

**Want:** <the wants or risks in PROPOSAL it serves>

**Checks:** <each feature and guideline it checks, linked>

**Acceptance:** <the test that passes or fails>

**Status:** ⬜ | ✅ <date> | ❌ <date>

### Measures

#### M1: <one sentence name>

<short description>

**Want:** <the wants or risks in PROPOSAL it serves>

**Checks:** <each feature and guideline it checks, linked>

**How:** <the sample it is measured on>

**Formula:**

```
M1 = <what is counted> / <what it is counted over>
```

**Last value:** <value> on <date>

### Benchmarks

#### B1: <one sentence name>

<short description>

**Want:** <the wants or risks in PROPOSAL it serves>

**Checks:** <each feature and guideline it checks, linked>

**Problem set:** <the fixed set it is scored on>

**Formula:**

```
B1 = <how the scores of the set combine into one>
```

**Last score:** <score> on <date>

### Comparisons

#### C1: <one sentence name>

<short description>

**Want:** <the wants or risks in PROPOSAL it serves>

**Checks:** <each feature and guideline it checks, linked>

**Against:** <the tool it is compared with>

**How:** <how both runs are made and scored>

**Formula:**

```
C1 = <how the two scores are set against each other>
```

**Last result:** <result> on <date>

### Thresholds

#### T1: <one sentence name>

<short description>

**Want:** <the wants or risks in PROPOSAL it serves>

**Checks:** <each feature and guideline it checks, linked>

**Limit:** <the limit never crossed>

**How:** <how it is checked>

**Status:** ⬜ | ✅ <date> | ❌ <date>

### Constraints

#### R1: <one sentence name>

<short description>

**Want:** <the wants or risks in PROPOSAL it serves>

**Checks:** <each feature and guideline it checks, linked>

**Condition:** <what must always hold>

**How:** <how it is checked>

**Status:** ⬜ | ✅ <date> | ❌ <date>
````
