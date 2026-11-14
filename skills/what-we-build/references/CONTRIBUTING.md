# CONTRIBUTING.md

CONTRIBUTING.md tells whoever changes the project how to make a change, a person from outside or an agent. GitHub links it from issues and pull requests, and `AGENTS.md` links it as the handbook.

---

## What is it

CONTRIBUTING.md holds these 3 things and leaves out these 4:

- [YES] setup.
- [YES] how work flows through branches, commits and reviews.
- [YES] where to ask.
- [NO] how to install it for use, which INSTALL holds.
- [NO] a link to INSTALL, since README links to it.
- [NO] a link to `AGENTS.md`, since `AGENTS.md` links here.
- [NO] a rule an agent must know before it acts, which `AGENTS.md` holds.

A writer follows these 3 rules:

- [MUST] state the bar for a change.
- [MUST] list the checks that must pass with the script that runs them.
- [MUST] link to the docs a contributor reads before a change, such as DESIGNS.

---

## You have it when

2 checks, and both must hold:

- A contributor can set up and send a change without asking anyone.
- The bar for a change is stated before they start.

---

## Skeleton

```markdown
# Contributing

---

## Before you start

<the bar for a change, and where to ask first>

---

## Set up

<how to set it up, or the script that does>

---

## Make a change

<branch, commit and review flow>

---

## Checks

<the checks that must pass, and how to run them>
```
