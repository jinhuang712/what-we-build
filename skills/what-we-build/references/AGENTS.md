# AGENTS.md

AGENTS.md is what every new window reads before it works. It holds what an agent cannot learn by reading the files, so a window that never loaded the skill still knows how the work goes here.

---

## What is it

AGENTS.md holds these 5 things and leaves out these 3:

- [YES] the rule to read everything again after a compaction.
- [YES] a read order.
- [YES] a layout.
- [YES] the legend of the 5 tags.
- [YES] the work rules, which *While you work* below gives.
- [NO] what the code already shows.
- [NO] how to set up, run the checks or send a change, which CONTRIBUTING holds.
- [NO] a rule a test, a hook or a linter holds, since the check itself holds it.

A writer follows these 2 rules:

- [MUST] open with the rule to read everything again after a compaction.
- [MUST] sort every list of rules by tag, `[MUST]` then `[NEVER]` then `[BETTER]`, also when the project's own rules join the work rules.

---

## While you work

These rules go in the project's `AGENTS.md`, so they reach a window that never loads this skill. The file carries the legend of the 5 tags too.

6 rules:

- [MUST] follow these rules strictly unless the user rejects one.
- [MUST] read every doc you work on in full.
- [MUST] scan these to see where things stand: `ROADMAP.md` · `ISSUES.md` · `TODO.md` · `GOALS.md`.
- [NEVER] give a doc to a subagent to read or write.
- [NEVER] use a script or a search in place of reading a doc in full.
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
│   ├── check what you touched against the rules
│   ├── You make a choice the DECISIONS guide counts as one
│   │   └── write it down at once
│   ├── You change a fact or a rule
│   │   └── search the docs for what it now contradicts
│   ├── Something in the tree below happens
│   │   └── update the docs it names in the same change
│   └── The change lands
│       └── before you report, fix what it left behind in the docs and `TODO.md`
├── A piece of work ends
│   ├── The work at hand is done and nothing is next
│   │   └── go through `TODO.md` with the user
│   └── A checkpoint ends or a release is near
│       ├── check the goals it names
│       └── A checkpoint ends
│           └── run the skill's start pass if it is installed
└── Other developers build on the project
    ├── say it may need a wiki
    └── let the user pick its form
```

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

## You have it when

3 checks, and all must hold:

- A window that never loaded the skill knows from it where to start and how the work goes.
- Every line passes the placement test.
- The legend of the 5 tags is in it.

---

## Skeleton

````markdown
# AGENTS.md

<what this file is for, in a line>

**Read again after a compaction.** <read the skill and every guide in full if it is installed, then every doc in the read order, before anything else>

---

## Tags

<the legend of the 5 tags>

---

## Read order

<n> docs:

1. <a doc, and what it holds>

---

## Layout

<n> facts:

- <where the docs live>

---

## While you work

<the rules and the two trees above>
````
