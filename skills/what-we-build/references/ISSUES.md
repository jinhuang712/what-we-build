# ISSUES.md

ISSUES.md holds the agreed work that adds no capability: a fix, a refactor, a chore and the like. FEATURES holds what the product does, and ISSUES holds the rest of the work it takes. ROADMAP puts every issue in a checkpoint, so its place there is its order. A done issue leaves the file, since git keeps its history.

## What is it

Point anything a [NO] line rules out to its home, or push back when it has none.

- [YES]   every open issue with enough context and evidence to act on.
- [YES]   open with a Summary, an ASCII tree in a code block of every issue by its type with what it is in a few words.
- [YES]   give each issue an ID in the format of the skill's *IDs* table so ROADMAP can point to it.
- [YES]   number the issues in the order they are written.
- [YES]   link an issue to the features and guidelines it touches.
- [NO]    a new capability, which FEATURES holds.
- [NO]    a question or a maybe nobody agreed to, which TODO holds.
- [NO]    when it comes or how far along it is, which ROADMAP holds.
- [NO]    the steps to do the work, which the session that does it decides from the code then.
- [NO]    a priority, since its place in ROADMAP is its order.
- [NO]    a done issue, since git keeps it and ROADMAP keeps a line of it.
- [NO]    the ID of a deleted issue given to a new one.
- [NO]    a link to ROADMAP, since ROADMAP links here.
- [WHEN]  work is agreed that adds no capability: write its issue and put it in a checkpoint in the same change.
- [WHEN]  an issue is done: delete it and its evidence files in the change that does it.
- [WHEN]  how to do an issue is still open: keep the issue and put the question in TODO as a `DISCUSSION`.

## Issue

- [YES]   one piece of work with a clear end, such as *a compacted window goes on without the reread*.
- [YES]   a type that names the kind of commit it lands as, such as `fix` or `refactor`.
- [NO]    a new capability, which is a feature.
- [NO]    a bag of work, such as *bugs found last week*.
- [WHEN]  one piece of work grows several ends: split it into issues.

## Fields

| Field | Holds |
|---|---|
| `type` | the kind of commit it lands as |
| `why` | what is wrong now, or what the work gains |
| `found` | where and how it was found, with the date |
| `branch` | the branch or worktree of the work |
| `evidence` | links to files in `plan/evidence/` such as logs or screenshots |
| `touches` | links to the features and guidelines it touches |
| `next` | what the work waits on, such as a decision of the user |

Use the fields an issue needs, and leave out the rest.

## You have it when

- A stranger can take any issue and act on it without asking anyone.
- Every issue sits in a checkpoint of ROADMAP.
- Nothing done is left in it.

## Skeleton

````markdown
# Issues

## Summary

```
Issues
├── fix
│   └── I1: <the work in a few words>
└── refactor
    └── I2: <the work in a few words>
```

## I1: <the work in a few words>

- type: fix
- why: <what is wrong now>
- found: <where and how, YYYY-MM-DD>
- evidence: <a link to a file in plan/evidence/>
- touches: <a link to each feature or guideline it touches>
````
