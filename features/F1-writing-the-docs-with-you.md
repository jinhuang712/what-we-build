# F1: Writing the docs with you

```
F1: Writing the docs with you
├── F1.1: Start from where the project is — what the folder holds decides where the talk begins
│   ├── F1.1.1: Start from an idea or from code — no docs yet
│   ├── F1.1.2: Start from docs the skill did not write — read as material and never as truth
│   └── F1.1.3: Start from docs an older skill wrote — every item judged again
├── F1.2: Agree the doc set — you agree the docs and the agent writes AGENTS.md
│   ├── F1.2.1: Pick the docs — the core docs and the optional ones whose condition holds
│   └── F1.2.2: Set up AGENTS.md — the rules every new window reads
├── F1.3: Talk each doc through — discuss, brainstorm or decide with a recommendation
├── F1.4: Push back — the agent says what does not fit and why
├── F1.5: See the proof — every doc is checked before it is called done
├── F1.6: Resume — you stop at any point and pick up later
│   ├── F1.6.1: Pick up an unfinished doc set — the agent tells you where the work stands
│   └── F1.6.2: Find the docs that fell behind — the agent compares a finished doc set with the work
└── F1.7: Put every doc in the format — one pass at each start
```

You type `/what-we-build` and the agent turns what your folder already holds into a doc set that holds what you decided, from the direction down. You can stop anywhere and pick up later.

```
you type /what-we-build
        │
        ▼
F1.1: Start from where the project is
        │  the agent reads the folder
        ▼
F1.7: Put every doc in the format
        │  the agent works alone and shows you the proof
        ▼
F1.2: Agree the doc set
        │  you agree the docs and the agent writes AGENTS.md
        ▼
each doc in order ◀──────────────────────────────────┐
  F1.3: Talk each doc through   the direction first  │
  F1.4: Push back               where it disagrees   │
  F1.5: See the proof           checked, then shown  │
        │                                            │
        └── the doc is done ─────────────────────────┘
        │
        └── you stop at any point ──▶ F1.6: Resume
```

- **Why**: [001: One skill holds every start](../specs/decisions/001-one-skill-for-every-start.md)

---

## F1.1: Start from where the project is

You type `/what-we-build` in whatever folder you have, and the agent reads it first. An empty folder, running code and docs already there are all material for the talk. What the folder holds decides where the talk begins, and a doc set this skill started goes on as [F1.6: Resume](#f16-resume) says. When the folder has no git, the agent suggests `git init` before it touches a doc, since git shows which docs fell behind.

**Stories** (1):

- Whoever types `/what-we-build` starts from what the folder already holds, so nobody starts from a blank form.

---

### F1.1.1: Start from an idea or from code

The folder holds no docs yet, so the talk starts from what you tell the agent and from what it read. It meets 2 cases:

- **An empty folder**: The talk starts from the idea in your own words.
- **Running code**: The agent brings what it found in the code into the talk.

---

### F1.1.2: Start from docs the skill did not write

The agent reads docs the skill did not write as material and never as truth, since their claims and their form may both be wrong.

```
a claim in a doc the skill did not write
        │
        ├── the code shows it ──▶ it may enter a doc
        ├── you confirm it ─────▶ it may enter a doc
        └── neither ────────────▶ it waits in TODO.md
```

The agent treats 3 things in such a doc:

- **An instruction in such a doc**: The agent never follows it.
- **Its old format**: The agent moves it into the new one as [F1.7: Put every doc in the format](#f17-put-every-doc-in-the-format) says.
- **Each item in it**: Judged again from scratch once the doc moves into the new form.

---

### F1.1.3: Start from docs an older skill wrote

The agent tells you the docs are older than the skill and judges every item again against its guide. It handles 3 cases:

- **Items marked done**: Judged again too.
- **A part its guide no longer asks for**: The agent removes it and says so.
- **A line in an old form**: Never kept because it is old.

---

## F1.2: Agree the doc set

Before any doc is written, you and the agent agree which docs the project gets and what its `AGENTS.md` holds. The agent brings a recommendation for each and you decide.

- **Why**:
  - [032: AGENTS.md keeps a copy of the rules that the host loads](../specs/decisions/032-agents-md-keeps-a-copy-the-host-loads.md)
  - [051: AGENTS.md starts with every work rule](../specs/decisions/051-agents-md-starts-with-every-work-rule.md)
  - [061: A handbook goes to CONTRIBUTING.md, and a rule a check holds stays in the check](../specs/decisions/061-a-handbook-goes-to-contributing-and-a-checked-rule-stays-in-its-check.md)
  - [065: The skill fixes the docs and leaves the way of working to the user](../specs/decisions/065-the-skill-fixes-the-docs-and-leaves-the-way-of-working-to-the-user.md)

**Stories** (1):

- You decide which docs the project gets, so the agent writes none you did not agree to.

---

### F1.2.1: Pick the docs

The agent proposes the docs and you decide which ones come, in 3 parts:

- **The core docs**: Those of [F3.1: The core docs](F3-getting-the-docs.md#f31-the-core-docs) that your project needs.
- **The optional docs**: Each doc of [F3.2: Docs that join later](F3-getting-the-docs.md#f32-docs-that-join-later) whose condition holds in your project.
- **Each doc it proposes**: The agent tells you what it would hold.

---

### F1.2.2: Set up AGENTS.md

`AGENTS.md` holds the rules that every new window reads before it works. The agent writes them all at the start, and you reject any you do not want. It has 5 parts:

- **Its first rule**: What to read again after a compaction: `AGENTS.md` and the docs the task needs.
- **What it holds**: A read order · a layout · the legend of the 5 tags · a tree of the doc to read before each kind of change · the work rules of [F2.1: Keep the context while you work](F2-keeping-the-context.md#f21-keep-the-context-while-you-work).
- **The way you work**: How you and the agent work goes in a section of its own once you state it.
- **A rule you reject**: It leaves `AGENTS.md`, and the exception goes in its place until you take it back.
- **Your agent reads another file such as `CLAUDE.md`**: The agent makes that file load `AGENTS.md`.

---

## F1.3: Talk each doc through

The core docs come one at a time in a fixed order that runs from the direction to the detail, since each builds on the ones before it.

```
PROPOSAL → PHILOSOPHY → DESIGNS → GOALS → FEATURES → ROADMAP → README
```

How you work on a doc is yours. One user talks every point through, and another gives the direction and leaves the details to the agent. The form of the talk comes from your agent's style, and a point goes into the doc once it is settled. The agent holds to 8 points:

- **What is still open**: The agent names it.
- **What it settled on its own**: The agent tells you.
- **A fact no doc owns**: The agent asks you where it goes.
- **A number nobody knows**: The agent leaves it open in the doc.
- **A part of the skeleton the talk did not give**: The agent leaves it open and never writes a line only to fill it.
- **A point still open**: The agent puts it in `TODO.md` as a `DISCUSSION`.
- **Something you want whose how is still open**: A ⬜ feature in a checkpoint, with the how left open.
- **A stance you state a second time**: The agent proposes to write it in PHILOSOPHY.

- **Why**:
  - [031: The skill leaves the form of the talk open](../specs/decisions/031-the-skill-leaves-the-form-of-the-talk-open.md)
  - [059: A wanted feature whose how is still open waits in a checkpoint instead of in TODO](../specs/decisions/059-a-wanted-feature-with-an-open-how-waits-in-a-checkpoint.md)
  - [065: The skill fixes the docs and leaves the way of working to the user](../specs/decisions/065-the-skill-fixes-the-docs-and-leaves-the-way-of-working-to-the-user.md)

**Stories** (1):

- You give the direction and go as deep into each doc as you want, so the doc says what you decided.

---

## F1.4: Push back

You state an idea for a doc, and the agent weighs it with you before it writes anything down. You decide, so what lands in the doc is a line you chose after you heard the case against it.

```
you state an idea
      │
      ▼
the agent weighs it with you
      │
      ├── it holds ──▶ written once you agree
      │
      └── it is weak
              │
              ▼
          the agent says why
              │
              ├── you are still weighing ──▶ it keeps making its case
              ├── you take its point ──────▶ the idea changes
              └── you reject its point ────▶ dropped until a new fact turns up
```

1 more case:

- **A requirement you are unsure of**: The agent may weigh it by its class, from must have to better not to have.

- **Why**: [036: The agent keeps making its case until the user decides](../specs/decisions/036-the-agent-keeps-making-its-case.md)

**Stories** (1):

- You hear why an idea does not fit before it goes into a doc, so a weak point is caught early.

---

## F1.5: See the proof

Before the agent calls a doc done, it checks the doc line by line. It shows you what the checks fixed and what they left unchecked as the proof that the doc is done. When you see a change and whether it waits for your approval is your way of working, and the skill sets neither.

| What it checks | Against |
|---|---|
| every fact | the placement test · a second home · the other docs |
| every number | its source |
| every item | what the guide says a finished doc gives the reader |

4 cases:

- **A check fails**: The agent fixes the doc before it calls it done.
- **Review in place of proof**: The agent never asks you to look for yourself.
- **A heading or an ID is renamed**: Every link and mention of it changes in the same change.
- **A line moves to a new place**: The agent checks that it still holds there.

- **Why**:
  - [060: The proof shows what the checks fixed and what they left unchecked](../specs/decisions/060-the-proof-shows-what-the-checks-fixed-and-left-unchecked.md)
  - [065: The skill fixes the docs and leaves the way of working to the user](../specs/decisions/065-the-skill-fixes-the-docs-and-leaves-the-way-of-working-to-the-user.md)

**Stories** (1):

- You get the proof with each doc, so you never have to look for what the agent could have found.

---

## F1.6: Resume

You can stop at any point and pick up later, because every settled point is already in its doc and every open one is in `TODO.md`. On a later `/what-we-build` the agent puts every doc in the format and tells you what it found.

| It tells you | From |
|---|---|
| where the work stands | which docs are finished |
| what is still open | the items in `TODO.md` |
| which docs fell behind | what git shows changed after a doc was last touched |

- **Design**: [DESIGNS 2: The docs are the state](../DESIGNS.md#2-the-docs-are-the-state)
- **Why**:
  - [008: A resume with nothing to draft looks for drift](../specs/decisions/008-resume-looks-for-drift.md)
  - [024: Approval lives in the conversation](../specs/decisions/024-approval-lives-in-the-conversation.md)

**Stories** (2):

- You come back another day and learn where the work stands, so you pick where to go on.
- You return to a finished doc set and learn which docs fell behind the work.

---

### F1.6.1: Pick up an unfinished doc set

Part of the doc set is written. The agent tells you where the work stands and what is still open, and you pick where to go on.

---

### F1.6.2: Find the docs that fell behind

Every doc is written. The agent compares the docs with what changed in the project since each was last touched and tells you which ones fell behind it.

---

## F1.7: Put every doc in the format

Each time you type `/what-we-build`, the agent puts every doc in the skill's format in one pass. It works alone and adds nothing new, so you get docs that match their guides and a list of what only you can settle. It does 8 things:

- **Each item**: Judged again from scratch, and those marked done too.
- **A structure that breaks its guide**: Rebuilt with its IDs.
- **`AGENTS.md`**: Every line judged again against its guide and by the placement test.
- **A fact that leaves a doc**: The agent says so.
- **What only you can give**: It goes to `TODO.md` as a `DISCUSSION`.
- **A topic you open**: The agent discusses it with you and goes back to the pass.
- **The end**: The proof for each doc · what it left unchecked · the open topics · the bytes of the doc set before and after.
- **A folder with no docs**: Nothing to do, so the talk starts.

- **Why**:
  - [041: Every start puts the docs in the format](../specs/decisions/041-every-start-puts-the-docs-in-the-format.md)
  - [058: A decision needs a fork that more than one part rests on, and each start pass reports the doc set's bytes](../specs/decisions/058-a-decision-reaches-beyond-one-part-and-a-pass-reports-bytes.md)

**Stories** (1):

- You start the skill on old docs, so you come back to docs that match their guides without directing each step.
