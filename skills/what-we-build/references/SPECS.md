# specs/

The specs folder explains how each part of the project works, like a technical design written for readers outside the team. A spec reads like a short paper: prose that explains, with ASCII diagrams where several parts talk to each other. A reader who has not seen the code can follow how the part works.

---

## What is it

A spec describes a part as it is built.

A spec holds this 1 thing and leaves out these 6:

- [YES] the mechanism of one part of the project in a file of its own.
- [NO] what the user sees, which FEATURES holds.
- [NO] the guidelines the design must meet, which DESIGNS holds.
- [NO] the forks behind it, which `specs/decisions/` holds.
- [NO] the options weighed on the way, since they are process files.
- [NO] a link to another spec or to the doc it serves.
- [NO] how a part not built yet will work, which the session that builds it decides from the code then.

A writer follows these 3 rules:

- [MUST] link a spec to its decisions.
- [MUST] keep `specs/UIUX.md` when the project has a visual interface, as the [UIUX](UIUX.md) guide says.
- [MUST] update the spec when a better implementation lands.

---

## Part

A part is these 2 things and is not these 2:

- [YES] a piece of the project with a mechanism of its own, such as *the permission check* or *compaction* in Claude Code.
- [YES] a thing that may have the same name as a FEATURES group, as *Hooks* can be both.
- [NO] a feature, since one part can serve many features and one feature can use many parts.
- [NO] a single code file.

A writer follows these 2 rules:

- [MUST] give a part one spec file when it has a mechanism a reader cannot follow from its code.
- [MUST] split a part into specs of its own when it grows too large for a short paper.

---

## You have it when

2 checks, and both must hold:

- A reader who has not seen the code can follow how the part works.
- It agrees with the code, or the user knows where it does not.

---

## Skeleton

```markdown
# <Part>

<what the part does and why it exists, in a paragraph>

<the mechanism in prose, with a diagram>
```
