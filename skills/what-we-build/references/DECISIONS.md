# specs/decisions/

The decisions folder records the forks the project took, 3 things for each:

- What we chose.
- What we did not choose.
- Why.

It keeps the reason alive after the people who knew it have moved on. One decision is one short file. DESIGNS, FEATURES and the specs link to it instead of retelling it.

---

## What is it

The folder holds these 3 things and leaves out these 3:

- [YES] only the decisions in force, since git keeps the rest.
- [YES] each decision with its alternatives and what it costs.
- [YES] a decision about the whole design and one about a feature in the same folder.
- [NO] how the chosen thing works, which `specs/` holds.
- [NO] what the user sees, which FEATURES holds.
- [NO] a link to any doc, since the docs that rest on a decision link to it.

A writer follows these 3 rules:

- [MUST] keep the title to the choice in one line, such as "Settings live in JSON files instead of a settings screen".
- [MUST] keep a file short and numbered so the folder lists the decisions in order.
- [NEVER] put the reason in the title, since it goes in the file.

---

## Decision

A decision needs all 3 of its `[YES]` lines and is none of its 4 `[NO]` lines:

- [YES] a fork where another way was weighed.
- [YES] a choice that more than one part or feature rests on.
- [YES] a reason the code does not show.
- [NO] a detail of one screen or one command such as the default of one flag, which its doc holds.
- [NO] a choice still open, which TODO holds as a `DISCUSSION`.
- [NO] a change that only says what changed, which CHANGELOG holds.
- [NO] a commitment every design must meet, which DESIGNS holds.

---

## You have it when

2 checks, and both must hold:

- A reader can tell what was chosen and what was not without asking.
- The reason is one the code cannot show.

---

## Skeleton

```markdown
# NNN. <the choice, as a statement>

Decided: YYYY-MM-DD

---

## The problem

<what forced a choice>

---

## The choice

<what we chose>

---

## Not chosen

<each alternative, and why not>

---

## Consequences

<what it costs, and what follows from it>
```
