# AGENTS.md

Guidance for coding agents working on what-we-build. It holds what an agent cannot learn by reading the files.

---

## Tags

A list of tagged lines holds one family, and the sentence before it says which. A definition line completes that sentence. The 5 tags run in the order below.

| Family | Tag | Means |
|---|---|---|
| Definition | `[YES]` | what a thing is or holds |
| Definition | `[NO]` | what it is not or leaves out |
| Rule | `[MUST]` | required |
| Rule | `[NEVER]` | forbidden |
| Rule | `[BETTER]` | preferred, not required |

A condition of three lines or more in one list is a tree. A reader follows every branch that applies, since several cases can hold at once.

---

## Read order

When the window is new or was compacted, read the ones the task needs, in full and in this order, 8 docs:

1. [SKILL.md](skills/what-we-build/SKILL.md) and every guide in [references/](skills/what-we-build/references/): the rules every doc follows.
2. [PHILOSOPHY.md](PHILOSOPHY.md): the thought every change agrees with.
3. [DESIGNS.md](DESIGNS.md): the guidelines a change must meet.
4. [FEATURES.md](FEATURES.md) and each group file in [features/](features/): what the skill does.
5. [ROADMAP.md](ROADMAP.md): where the work stands.
6. [GOALS.md](GOALS.md): what is checked and its last result.
7. [ISSUES.md](ISSUES.md): the agreed work that adds no capability.
8. [TODO.md](TODO.md): what nobody has agreed to do yet.

---

## Layout

The layout has 5 facts:

- The core docs sit at the root with ISSUES, TODO, CHANGELOG and INSTALL.
- [features/](features/) holds one file per feature group.
- `specs/` holds ARCHITECTURE and `decisions/`.
- The skill lives in `skills/what-we-build/`, with a guide per doc in [references/](skills/what-we-build/references/).
- This repo does not use `plan/`.

---

## While you work

7 rules:

- [MUST] follow these rules strictly unless the user rejects one.
- [MUST] read a doc in the main window, in full, before you write or restructure it.
- [MUST] read a doc's outline and the section you change before a small edit such as a mark or one item.
- [MUST] update ROADMAP in the same change whenever work is agreed, starts or lands.
- [NEVER] hand a doc to a subagent to read or write.
- [NEVER] use a script or a search in place of reading what you change.
- [NEVER] check the goals for a small change.

Work meets 14 cases. Follow every branch that applies, since several can hold at once:

```
What is happening?
├── The user stops you
│   └── stop at once, with all your agents
├── A doc and something disagree
│   ├── The user says something a doc contradicts
│   │   └── say so before you act
│   └── You find a contradiction
│       ├── tell the user
│       └── pick no side
├── You are about to change something
│   ├── read the doc that owns it first
│   └── The work needs the code
│       └── a subagent may read it
├── You change something
│   ├── You make a choice the DECISIONS guide counts as one
│   │   └── write it in `specs/decisions/` at once
│   ├── You change a fact or a rule
│   │   └── search the docs for what it now contradicts
│   ├── Something in the update tree below happens
│   │   └── update the docs it names in the same change
│   ├── The change is made
│   │   └── run the check in *Writing a doc* of SKILL.md on what it touched
│   └── The change lands
│       └── before you report, fix what it left behind in the docs and TODO.md
├── A piece of work ends
│   ├── The work at hand is done and nothing is next
│   │   └── go through TODO.md with the user
│   └── A checkpoint ends or a release is near
│       ├── check the goals it names in GOALS.md
│       └── A checkpoint ends
│           └── run the skill's start pass
└── Other developers build on the project
    ├── tell the user it may need a wiki
    └── leave its form to the user
```

The tree names [SKILL.md](skills/what-we-build/SKILL.md) · [TODO.md](TODO.md) · [GOALS.md](GOALS.md) · the [DECISIONS guide](skills/what-we-build/references/DECISIONS.md).

Read only the docs the work needs.

```
What do you read?
├── Your window is new or was compacted
│   └── read the docs of the read order the task needs
├── You need to know where things stand
│   └── scan ROADMAP · ISSUES · TODO · GOALS
├── You are about to change something
│   └── What does it change?
│       ├── Why the project exists or how it thinks
│       │   ├── its reason, its wants or who it is for           PROPOSAL
│       │   ├── a stance that steers the whole project           PHILOSOPHY
│       │   └── a commitment the design must meet                DESIGNS
│       ├── What it does, and when
│       │   ├── what the user sees or does                       FEATURES
│       │   ├── how a screen looks                               specs/UIUX
│       │   ├── a command, its output or an exit code            CLI
│       │   ├── an effect with a test or a number                GOALS
│       │   ├── when it comes or how far along it is             ROADMAP
│       │   ├── agreed work that adds no capability              ISSUES
│       │   ├── a question nobody has answered                   TODO
│       │   └── what shipped in a release                        CHANGELOG
│       ├── How it is built
│       │   ├── how the parts fit                                specs/ARCHITECTURE
│       │   ├── how a part works inside                          specs/
│       │   └── a choice between ways                            specs/decisions/
│       └── How it is used and kept
│           ├── what a visitor reads first                       README
│           ├── how to install it                                INSTALL
│           ├── how to set up, run the checks or send a change   CONTRIBUTING
│           ├── a term of the project                            GLOSSARY
│           └── a rule for how the work is done                  AGENTS
└── A doc and something disagree
    └── read the doc that owns the fact and the thing that disagrees with it
```

The tree names these docs of this repo: [PROPOSAL.md](PROPOSAL.md) · [PHILOSOPHY.md](PHILOSOPHY.md) · [DESIGNS.md](DESIGNS.md) · [FEATURES.md](FEATURES.md) · [GOALS.md](GOALS.md) · [ROADMAP.md](ROADMAP.md) · [ISSUES.md](ISSUES.md) · [TODO.md](TODO.md) · [CHANGELOG.md](CHANGELOG.md) · [README.md](README.md) · [INSTALL.md](INSTALL.md) · [ARCHITECTURE.md](specs/ARCHITECTURE.md) · [specs/decisions/](specs/decisions/).

Update only the docs an event affects.

```
What just happened?
├── A requirement was agreed
│   ├── FEATURES           what it does
│   ├── ROADMAP            when it comes
│   └── GOALS              the effect it must have
├── Other work was agreed
│   ├── ISSUES             what it is and why
│   └── ROADMAP            when it comes
├── A change was done
│   ├── CHANGELOG          what shipped
│   ├── FEATURES           its status
│   ├── ROADMAP            its progress
│   ├── ISSUES             without the issue it did
│   ├── specs/             how the part works now
│   ├── ARCHITECTURE       how the parts fit now
│   ├── CLI                how it is called now
│   └── README, INSTALL    how it is used now
├── A decision was made       decisions/
├── A question stayed open    TODO
├── A todo was done           delete it from TODO
├── A number moved            GOALS
├── A commitment changed      DESIGNS
└── A new term appeared       GLOSSARY
```

---

## Rules

9 rules:

- [MUST] follow the skill's format and placement test, since this repo is the skill's first example.
- [MUST] keep [SKILL.md](skills/what-we-build/SKILL.md) within [T1: A short skill](GOALS.md#t1-a-short-skill) and put detail in the guides.
- [MUST] follow the guidelines in [DESIGNS.md](DESIGNS.md).
- [MUST] test the skill in real use first, and write test prompts from what they show.
- [MUST] show a change as its skeleton first and then as a diff of before and after.
- [MUST] get the user's approval once for the whole pass, before it lands on the branch it was forked from.
- [NEVER] use a script that checks the links and the facts in the docs, since a reader does.
- [NEVER] ask for approval file by file or commit by commit.
- [NEVER] settle a direction before you have discussed it with the user and looked at what exists together.

---

## How we work

The user gives the direction, and the agent settles the details and reports afterwards. A direction is a new want, a new stance or a thing the skill refuses to become.

---

## Exceptions

The user set these rules against the skill, and they hold until the user takes them back. There are 2:

- [MUST] mark a feature ✅ once `SKILL.md` or a guide holds the rule that asks for it, since only a real project shows whether an agent follows it.
- [NEVER] hold back a ✅ until a session shows an agent doing it, since ROADMAP and GOALS already measure that.

---

## Before you finish

2 rules:

- [MUST] check that each list of tagged lines in `skills/` holds one family of tags in the order of the legend, and that the count before each list and each tree is right.
- [MUST] check that what you added to `skills/` is Markdown in our own words, with examples that meet [DESIGNS 3: Examples the reader knows](DESIGNS.md#3-examples-the-reader-knows).

---

## Releasing

From 0.9.0 on, a release raises only Z, so the one after 0.9.0 is 0.9.1. A release takes 3 steps:

1. Move the *Unreleased* entries in `CHANGELOG.md` under the new version and date.
2. Go through every goal in [GOALS.md](GOALS.md) that can run by then.
3. Commit and tag `vX.Y.Z`, then push the branch and the tag.
