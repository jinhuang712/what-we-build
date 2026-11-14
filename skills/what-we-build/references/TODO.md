# TODO.md

TODO.md tracks what nobody has agreed to do yet, 2 kinds of it:

- Discussions to hold.
- Ideas to keep.

Each item has a priority, a type and a time. A reader sees what matters first and how old it is. Agreed work lives in FEATURES or ISSUES, and ROADMAP puts it in order.

---

## What is it

TODO.md holds this 1 thing and leaves out these 2:

- [YES] the open items, each with enough context and evidence to act on.
- [NO] agreed work, which FEATURES or ISSUES holds.
- [NO] what is already decided, which `specs/decisions/` holds.

A writer follows 1 rule and the tree below:

- [MUST] link an item to any file it needs, since an open item may sit anywhere.

An item may meet 2 cases. Follow every branch that applies:

```
What happens to an item?
├── A change handles it
│   └── delete the item and its evidence files in that change, since git keeps the history
└── It becomes agreed work
    ├── delete it
    └── write its feature or its issue in the same change
```

---

## Priority

An item has 1 of 3 priorities:

| Tag | Means |
|---|---|
| `P0` | blocks work now |
| `P1` | settled before the current checkpoint ends |
| `P2` | no deadline |

---

## Type

An item has 1 of 2 types:

| Tag | Means |
|---|---|
| `DISCUSSION` | a decision needed |
| `IDEA` | a maybe kept so it is not lost |

---

## Fields

An item has 8 fields:

| Field | Holds |
|---|---|
| `description` | what is open and why |
| `created` / `updated` | dates as `YYYY-MM-DD` |
| `status` | `OPEN` when ready or `HALT` when it waits on what `next` names |
| `found` | where and how it was found |
| `evidence` | links to files in `plan/evidence/` such as logs or screenshots |
| `next` | the next step |
| `blocks` | what waits for this item |
| `related` | links to related docs or items |

Use the fields an item needs, and leave out the rest.

---

## You have it when

3 checks, and all must hold:

- A stranger can take the top item and act on it without asking anyone.
- Every item has a priority and a type.
- Nothing handled is left in it.

---

## Skeleton

```markdown
# TODO

---

## ongoing

---

### [P1][DISCUSSION] <the question>

- description: <why it is open>
- created: YYYY-MM-DD
- status: OPEN
- found: <where, and how>
- evidence: <link to a file in plan/evidence/>
- blocks: <what waits for the answer>
- next: <the next step>

---

### [P2][IDEA] <the maybe>

- description: <what it would give>
- created: YYYY-MM-DD
```
