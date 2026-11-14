# FEATURES.md

FEATURES.md is the contract with the user: what the product does today, and what it will and won't do. A user reads it to learn what happens when they use it. A contributor reads it to see what exists and what was ruled out. It describes behavior from the user's side, never the code.

It comes fifth in the doc order: each feature delivers a want from the proposal within the design that DESIGNS sets. It holds every capability the project needs, so it is the bridge between the design, the build and the progress. Each feature links up to what it rests on and down to everything that builds it.

---

## What is it

Point anything a `[NO]` line rules out to its home, or push back when it has none.

FEATURES.md holds these 3 things and leaves out these 7:

- [YES] each feature's behavior from the user's side.
- [YES] each feature's status.
- [YES] each feature's stories in one sentence each that say who does what and for what.
- [NO] whether it works in real use, which GOALS holds.
- [NO] how a feature works inside, which `specs/` holds.
- [NO] the choices behind a feature, which `specs/decisions/` holds.
- [NO] type names and code paths the user never meets.
- [NO] how a story moves across the screens and how they look, which `specs/UIUX.md` holds.
- [NO] the flags and exit codes of a command, which `CLI.md` holds.
- [NO] the schedule or a version, which ROADMAP holds.

A writer follows these 9 rules and the tree below:

- [MUST] open with a Summary: an ASCII tree in a code block of every item, with its status and what it is in a few words.
- [MUST] split a feature with more than one case into sub-features, such as *F1.1.1: <name>*.
- [MUST] give each feature an ID in the format of the skill's *IDs* table, so other docs can point to it.
- [MUST] link a feature up to the design guidelines it rests on.
- [MUST] link a feature down to everything that builds it: the UIUX flow of each story · its commands · its specs · its decisions.
- [NEVER] write a setting with no reason.
- [NEVER] keep a feature that cannot reach what builds it.
- [NEVER] write a story in a template such as "As a … I want … so that …".
- [NEVER] link to GOALS or ROADMAP, since they link to FEATURES.

The writer may meet 5 cases. Follow every branch that applies:

```
What does the writer meet?
├── A feature
│   ├── It is built, with a gap
│   │   ├── mark it 🚧
│   │   └── name the gap beside the mark
│   ├── It is not built
│   │   └── Is it ruled out?
│   │       ├── Yes
│   │       │   └── list it in *Not planned*, with its reason
│   │       └── No, it may come later
│   │           └── give it a ⬜ in the tree
│   └── A PHILOSOPHY stance forces it
│       └── link the feature to the stance
└── FEATURES itself
    └── It holds more than ten features and sub-features
        ├── give each group a file of its own
        └── keep FEATURES.md as the index
```

---

## Group, feature and sub-feature

Each level has its own definition, so a reader can tell where an item belongs.

**A group** is these 3 things and is not these 2:

- [YES] an area of the product the user knows by name, such as *Sessions* or *Hooks* in Claude Code.
- [YES] every feature of that area.
- [YES] an area that a core GLOSSARY term may name.
- [NO] a code module the user never sees.
- [NO] one group per GLOSSARY term, since *Turn* is a term and not a group.

To find what a group must hold, follow this tree:

```
Does the area have specs and decisions yet?
├── Yes   they show what the group must hold
└── No    PROPOSAL and DESIGNS show it
```

**A feature** is these 3 things and is not this 1:

- [YES] one thing the user does or meets in its group, such as *Resume a session*.
- [YES] a thing with stories of its own.
- [YES] a thing that may grow into a group of its own once it gathers features of its own, as *Subagents* may grow out of *Tools*.
- [NO] a case of another feature.

**A sub-feature** is this 1 thing and is not these 2:

- [YES] one case of a feature, such as *Continue the latest session* under *Resume a session*.
- [NO] a thing the user does on its own.
- [NO] a level below it, since its own cases go in its description.

**`<description>`**

Each group, feature and sub-feature has one in the skeleton. It answers the reader's questions from the user's side.

It holds these 3 things and leaves out this 1:

- [YES] what it does for the user and what they end up with.
- [YES] how the user uses it step by step.
- [YES] when it applies, when it does not and when it fails.
- [NO] who uses it and what they gain, which its stories hold.

A writer follows these 6 rules:

- [MUST] open with a paragraph.
- [MUST] give a number or a limit that the user meets.
- [NEVER] make up an answer for a question that does not apply.
- [NEVER] write steps, cases or separate points out in a paragraph.
- [NEVER] add a **Description** header.
- [BETTER] say where the user meets it, such as a command or a screen.

---

## Weighing a requirement

A requirement can be weighed by its class, which follows the Kano model. It is a tool for when it helps, not a label every feature carries. There are 5 classes:

| Class | With it | Without it |
|---|---|---|
| must have | taken for granted | the product does not hold |
| magical | the product changes in kind | nobody thought to ask |
| better to have | a better experience | still usable |
| invalid | no difference | no difference |
| better not to have | a worse experience | better off |

A writer follows these 2 rules:

- [MUST] push back on a requirement that is invalid or better not to have, and list it in *Not planned* once the user agrees.
- [BETTER] weigh a requirement by its class when it is unclear whether it belongs.

---

## The index and the group files

The index holds and a group file holds these 4 things, and the two leave out 2:

- [YES] in the index: the status legend and the Summary of every item, with its status.
- [YES] in the index: *Not planned*.
- [YES] in a group file: a tree of its own items.
- [YES] in a group file: its features.
- [NO] in a group file: a status, since the index holds it.
- [NO] in a group file: a link to the index.

A writer follows these 3 rules:

- [MUST] name a group file after its group, such as `features/F1-sessions.md`.
- [MUST] link each group in the index to its file.
- [MUST] fix every link to a group's features when the group moves into a file.

---

## You have it when

4 checks, and all must hold:

- A user can predict what happens when they use a feature, and when it fails.
- Every want in the proposal is a feature or sits in *Not planned*.
- No line describes the code.
- A reader can reach each feature's reason and its build from the feature.

---

## Skeleton

````markdown
# Features

<what the status marks mean: ✅ built · 🚧 built, with a gap named beside it · ❔ claimed and not yet run · ⬜ planned>

---

## Summary

```
Features
└── ⬜ F1: <group> — <what it is in a few words>
    └── ⬜ F1.1: <name> — <what it is in a few words>
```

---

## F1: <group>

**Status**: ⬜

<description>

---

### F1.1: <name>

**Status**: ⬜

<description>

- **Stance**: <the PHILOSOPHY stance that forces it, if one does>
- **Design**: <the DESIGNS guidelines it rests on>
- **Commands**: <its commands in CLI.md>
- **How it works**: <its specs>
- **Why**: <each decision as its ID with a short name, linked>

**Stories** (<n>):

- <who does what, for what> → <its flow in specs/UIUX.md, when there is one>

---

#### F1.1.1: <name>

**Status**: ⬜

<description>

---

## Not planned

<n> things the project will not build:

- **<not this>**: <why>
````

The index, once the groups have files of their own:

````markdown
# Features

<what the status marks mean>

---

## Summary

```
Features
└── ⬜ F1: <group> — <what it is in a few words>
    └── ⬜ F1.1: <name> — <what it is in a few words>
```

---

## Groups

<n> groups:

- [F1: <group>](features/F1-<group>.md)

---

## Not planned

<n> things the project will not build:

- **<not this>**: <why>
````

A group file:

````markdown
# F1: <group>

```
F1: <group>
└── F1.1: <name> — <what it is in a few words>
```

<description>

---

## F1.1: <name>

<description>

- **Stance**: <the PHILOSOPHY stance that forces it, if one does>
- **Design**: <the DESIGNS guidelines it rests on>
- **Commands**: <its commands in CLI.md>
- **How it works**: <its specs>
- **Why**: <each decision as its ID with a short name, linked>

**Stories** (<n>):

- <who does what, for what> → <its flow in specs/UIUX.md, when there is one>
````
