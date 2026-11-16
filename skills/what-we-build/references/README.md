# README.md

The README is the front door. A visitor reads it in about thirty seconds to decide whether the project is for them. Then they read it to start using it. It summarizes the other docs at pitch level and points to them.

It comes last, because it sums up the docs before it.

---

## What is it

Point anything a `[NO]` line rules out to its home, or push back when it has none.

README.md holds these 3 things and leaves out these 2:

- [YES] what it is, and what it does in a few bullets.
- [YES] how to install it in one line.
- [YES] an architecture diagram that sums up `specs/ARCHITECTURE.md`, which you recommend.
- [NO] detail another doc owns, even as a copy.
- [NO] a fact written only in the README.

A writer follows these 9 rules:

- [MUST] open with a hero image and the tagline.
- [MUST] lead with the one constraint that sets the project apart.
- [MUST] show how to use it with the first real task from start to result.
- [MUST] use emoji where they carry meaning, such as a mark beside each capability.
- [MUST] put color on the page through the hero and the diagrams, with badges and callouts.
- [MUST] link each doc once in *Docs*, and copy no status.
- [MUST] link INSTALL from *Install* too so whoever changes the one line finds the rest.
- [NEVER] use emoji as decoration on every line.
- [NEVER] keep an optional section with no owner doc behind it.

---

## Optional sections

Add a section only when the project needs it. Each one summarizes its owner doc. There are 10:

| Section | Add when | Owner |
|---|---|---|
| Architecture | recommended with `specs/ARCHITECTURE.md` | `specs/ARCHITECTURE.md` |
| Demo | a screenshot or recording that shows it faster than words | — |
| Why | a reason not obvious from what it is | PROPOSAL |
| Examples | a real case that teaches faster than the rules | FEATURES |
| Configuration | settings a user will change | FEATURES |
| How it compares | questions on how it differs from a known tool | PROPOSAL |
| FAQ | the same questions again and again | the doc that owns each answer |
| Known limits | a limit to know before trying it | FEATURES |
| Contributing | a `CONTRIBUTING.md` | CONTRIBUTING |
| Acknowledgements | work it builds on | `specs/decisions/` |

---

## You have it when

3 checks, and all must hold:

- A visitor can decide in thirty seconds whether the project is for them.
- A user can install it and finish a first task without asking anyone.
- Nothing is written only here.

---

## Skeleton

```markdown
# <Name>

![<Name>](<path to the hero image>)

> <tagline>

<what it is, and what sets it apart>

---

## What it does

- <a mark> **<a capability>**: <what it does, in a line>

---

## Install

<one line>

<a link to INSTALL.md, when there is one>

---

## How to use

<the first real task, from start to result>

---

## Architecture

<the diagram from specs/ARCHITECTURE.md>

---

## Docs

<a link to every other doc>

---

## License
```
