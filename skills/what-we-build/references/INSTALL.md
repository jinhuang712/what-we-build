# INSTALL.md

INSTALL.md holds everything about installing beyond the one line in the README. A user reads it when that line is not enough.

---

## What is it

Point anything a `[NO]` line rules out to its home, or push back when it has none.

INSTALL.md holds these 4 things and leaves out these 4:

- [YES] what must be in place first.
- [YES] every way to install it.
- [YES] how to update it and how to remove it.
- [YES] what to do when the install fails.
- [NO] how to use it, which README and FEATURES hold.
- [NO] how to deploy a service, which RUNBOOK holds.
- [NO] how to set up for development, which CONTRIBUTING holds.
- [NO] a link to another doc, since README links to INSTALL.

A writer follows these 4 rules:

- [MUST] put the most common way first.
- [MUST] end each way with how to check that it worked.
- [NEVER] write a step that does not work as written.
- [NEVER] list a way to install that nobody has tried.

---

## You have it when

2 checks, and both must hold:

- A user on any supported setup can install it without asking anyone.
- Every way ends with a check.

---

## Skeleton

```markdown
# Install

<what must be in place first>

---

## <Way>

<the steps, then how to check that it worked>

---

## Update

---

## Remove

---

## When it fails

<what the user sees, and what to do>
```
