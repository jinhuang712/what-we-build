# specs/ARCHITECTURE.md

ARCHITECTURE.md is the map of the whole project. A new contributor reads it first to learn what the parts are and where to look. It stays at the macro level. How each part works inside goes in that part's own spec. A part is what the [SPECS](SPECS.md) guide calls one.

---

## What is it

Point anything a `[NO]` line rules out to its home, or push back when it has none.

ARCHITECTURE.md holds these 3 things and leaves out these 5:

- [YES] the parts and what each one does.
- [YES] how the parts connect.
- [YES] where each part lives in the code.
- [NO] how a part works inside, which its spec in `specs/` holds.
- [NO] the guidelines the design must meet, which DESIGNS holds.
- [NO] the forks behind the shape, which `specs/decisions/` holds.
- [NO] what the user sees, which FEATURES holds.
- [NO] a link to any doc but the specs of its parts.

A writer follows these 4 rules:

- [MUST] open with a diagram of the whole.
- [MUST] name each part by what it does.
- [MUST] name each part's folder rather than its files, because folders change less often.
- [MUST] link a part's spec when it has one.

---

## You have it when

4 checks, and all must hold:

- It opens with a diagram of the whole.
- A new contributor knows where to look for any change.
- Every part in the code is on the map.
- Nothing in it explains how a part works inside.

---

## Skeleton

```markdown
# Architecture

<what the project does, in one paragraph>

<a diagram of the parts and how they connect>

---

## <Part>

<what it does, in a few lines>

<the folder it lives in>
```
