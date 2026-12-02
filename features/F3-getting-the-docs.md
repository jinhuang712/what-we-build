# F3: Getting the docs

```
F3: Getting the docs
├── F3.1: The core docs — the docs most projects start with
├── F3.2: Docs that join later — the recommended docs and the ones a project grows into
├── F3.3: A guide per doc — what each doc owns and what it leaves out
├── F3.4: A default layout — the reasons at the root with specs/ and plan/ beside them
└── F3.5: Wording rules — short bullets and one name per thing
```

A project gets the docs it needs and no more, and the agent writes each one by its guide.

- **Design**: [DESIGNS 1: A short core with detail beside it](../DESIGNS.md#1-a-short-core-with-detail-beside-it)
- **Why**: [005: One guide file per kind of doc](../specs/decisions/005-one-guide-per-kind-of-doc.md)

---

## F3.1: The core docs

Most projects start with seven core docs, and each answers one question. The agent picks the ones your project needs and you decide.

| Doc | Answers |
|---|---|
| PROPOSAL | Why did we start this? |
| PHILOSOPHY | Why is it this way? |
| DESIGNS | What must the design always satisfy? |
| GOALS | What do we check, and when? |
| FEATURES | What does it do, and what will it do? |
| ROADMAP | When, and how far along? |
| README | What is this, and how do I start? |

- **Why**: [057: The agent picks the docs a project needs](../specs/decisions/057-the-agent-picks-the-docs.md)

**Stories** (1):

- You get the core docs your project needs, so a small project carries no empty doc.

---

## F3.2: Docs that join later

Four docs are recommended from the start, so a piece of work, a question, a change or a choice has a home at once. The others join only when their condition holds in the project. CLI is required once its condition holds, so a script can rely on the commands.

| Doc | Joins when |
|---|---|
| ISSUES | recommended from the start |
| TODO | recommended from the start |
| CHANGELOG | recommended from the start |
| `specs/decisions/` | recommended from the start |
| `specs/` | a part whose working needs explaining |
| ARCHITECTURE | more than one part worth a spec |
| UIUX | a visual interface with prototype pages beside it |
| GLOSSARY | terms of its own or two words for one thing |
| INSTALL | more than one install line |
| CONTRIBUTING | a public project open to contributions, or checks every change must pass |
| SECURITY | a way to report a vulnerability |
| RUNBOOK | a service someone keeps running |
| CLI | required with a command line a person or a program calls |

- **Why**:
  - [053: A project with a command line must have CLI.md](../specs/decisions/053-a-project-with-a-command-line-must-have-cli-md.md)
  - [061: A handbook goes to CONTRIBUTING.md, and a rule a check holds stays in the check](../specs/decisions/061-a-handbook-goes-to-contributing-and-a-checked-rule-stays-in-its-check.md)
  - [062: Agreed work that adds no capability lives in ISSUES.md](../specs/decisions/062-agreed-work-that-adds-no-capability-lives-in-issues-md.md)

**Stories** (2):

- You add an optional doc only when the project needs it, so you keep no doc without a job.
- You call a project from a script and find every command and exit code in one doc, so you need not read its code.

---

## F3.3: A guide per doc

Each kind of doc has a guide. The agent reads SKILL.md and every guide in full itself before it writes or restructures a doc. A small edit such as a mark reads the doc's outline and the section it changes. When it says the skill asks for something, it quotes the line. It holds to 3 points:

- **Something the guide rules out**: The agent names the doc that holds it.
- **A rule you reject**: The agent writes the exception in `AGENTS.md` until you take it back.
- **A form other than the skeleton**: Only when you reject the skeleton.

| A guide holds | What it settles |
|---|---|
| definition lines and rule lines | what the doc holds and leaves out, and how to write it |
| what its core idea is and is not | where a model tends to blur the doc |
| the docs its doc may link to | which links are allowed |
| *You have it when* | what a finished doc gives the reader |
| a skeleton | the form the doc starts from |

- **Why**:
  - [034: The rules for a doc are hard and every guide is read at the start](../specs/decisions/034-hard-rules-and-every-guide-read.md)
  - [040: A rule holds unless the user rejects it](../specs/decisions/040-a-rule-holds-unless-the-user-rejects-it.md)
  - [044: Every feature sits in the tree](../specs/decisions/044-every-feature-sits-in-the-tree.md)
  - [048: Each checkpoint picks the goals it runs from GOALS](../specs/decisions/048-each-checkpoint-picks-the-goals-it-runs.md)
  - [050: ROADMAP keeps each checkpoint's goal results](../specs/decisions/050-roadmap-keeps-each-checkpoints-goal-results.md)
  - [058: A decision needs a fork that more than one part rests on, and each start pass reports the doc set's bytes](../specs/decisions/058-a-decision-reaches-beyond-one-part-and-a-pass-reports-bytes.md)
  - [063: The docs say what the work is, and the session that does it decides how](../specs/decisions/063-the-docs-say-what-the-work-is-and-the-session-that-does-it-decides-how.md)

**Stories** (2):

- The agent reads every guide before it touches a doc, so each doc holds only what it owns.
- You ask why a doc must look a certain way and get the line that says so.

---

## F3.4: A default layout

You choose where the docs live, and each doc keeps its name wherever it sits. You also decide with the agent whether `AGENTS.md` records the layout. Unless you choose otherwise, the agent suggests this one.

```
<project>/
├── PROPOSAL.md … README.md   the reasons and the contract
├── features/                 one file per group past ten features and sub-features
├── specs/                    how each part works
│   └── decisions/            the choices and the ways not taken
└── plan/                     GOALS, ROADMAP, ISSUES and TODO
    └── evidence/             the files that issues and TODO items point to
```

- **Why**: [020: The reasons sit at the root, and the plan sits in plan/](../specs/decisions/020-reasons-at-the-root-plans-in-plan.md)

**Stories** (1):

- You keep the default layout or choose your own, and each doc keeps its name wherever it sits.

---

## F3.5: Wording rules

The docs come out in plain and precise English, so a reader finds a fact fast and understands it the first time. The same rules hold in every doc, and the table sorts them in 14 kinds.

| What | How it is written |
|---|---|
| an explanation | a short paragraph with the answer first |
| separate points | a list with one sentence per bullet and at most one comma |
| a list inside a bullet | ` · ` after a colon or sub-bullets when it grows |
| a thing | one name everywhere |
| an ID | always with its name like "T1: A short skill" |
| a file or an ID another doc holds | a link wherever the doc's guide allows |
| a number | its source or left open |
| a date | `YYYY-MM-DD` |
| a status | the same marks in every doc |
| code | a script named in place of pasted code |
| a list | a count before it |
| a heading | a `---` line above it, from the second on |
| a sentence | whole, with its subject and its verb |
| a tag | one of 5 in two families, a definition or a rule |

- **Why**:
  - [013: The comma rule holds for bullets, and PHILOSOPHY argues in prose with any structure](../specs/decisions/013-the-comma-rule-holds-for-bullets.md)
  - [042: An ID follows the structure](../specs/decisions/042-an-id-follows-the-structure.md)
  - [047: A list in a bullet keeps middots after a colon or moves to sub-bullets](../specs/decisions/047-a-list-in-a-bullet-keeps-middots-or-sub-bullets.md)

**Stories** (1):

- A reader finds a fact on the first read, because every doc uses the same plain wording.
