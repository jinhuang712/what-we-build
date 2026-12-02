# AGENTS.md

AGENTS.md is what every new window reads before it works. It holds what an agent cannot learn by reading the files, so a window that never loaded the skill still knows how the work goes here.

---

## What is it

AGENTS.md holds these 6 things and leaves out these 3:

- [YES] the rule for what to read again after a compaction.
- [YES] a read order.
- [YES] a layout.
- [YES] the legend of the 5 tags.
- [YES] the work rules, which *While you work* below gives.
- [YES] the way the user and the agent work, when the user stated one.
- [NO] what the code already shows.
- [NO] the handbook, which CONTRIBUTING holds: how to set up · run the checks · send a change.
- [NO] a rule that a check holds, since the check itself holds it.

A writer follows these 2 rules:

- [MUST] open with the rule for what to read again after a compaction.
- [MUST] sort every list of rules by tag: `[MUST]` · `[NEVER]` · `[BETTER]`, also when the project's own rules join the work rules.

---

## While you work

These rules go in the project's `AGENTS.md`, so they reach a window that never loads this skill. The file carries the legend of the 5 tags too.

7 rules:

- [MUST] follow these rules strictly unless the user rejects one.
- [MUST] read a doc in full before you write or restructure it.
- [MUST] read a doc's outline and the section you change before a small edit such as a mark or one item.
- [MUST] update ROADMAP in the same change whenever work is agreed, starts or lands.
- [NEVER] give a doc to a subagent to read or write.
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
│   ├── check what you touched against the rules
│   ├── You make a choice the DECISIONS guide counts as one
│   │   └── write it down at once
│   ├── You change a fact or a rule
│   │   └── search the docs for what it now contradicts
│   ├── Something in the update tree below happens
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

Read only the docs the work needs.

```
What do you read?
├── Your window is new or was compacted
│   └── read again as the rule at the top says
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

4 checks, and all must hold:

- A window that never loaded the skill can start from AGENTS.md and know how the work goes here.
- That window can name from AGENTS.md alone the doc to read before it changes anything.
- Every line of AGENTS.md has AGENTS.md as its home by the placement test.
- AGENTS.md holds the legend of the 5 tags.

---

## Skeleton

````markdown
# AGENTS.md

<what this file is for, in a line>

**Read again after a compaction.** <read this file and the docs of the read order the task needs before anything else, and the skill and every guide in full before you write or restructure a doc, if it is installed>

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

<the rules and the three trees above>

---

## How we work

<the way the user stated: who settles what and when the user sees a change. Leave the section out when the user stated none>
````
