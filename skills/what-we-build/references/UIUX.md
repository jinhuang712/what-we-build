# specs/UIUX.md

UIUX.md explains how the product looks and moves. The screens are how the stories in FEATURES are carried out, so each story becomes a flow here, drawn across the screens it passes. A designer or a developer reads it before touching the interface. It is also the way into `prototype/`, because every screen links to its page there.

It is a spec in `specs/`.

---

## What is it

Point anything a `[NO]` line rules out to its home, or push back when it has none.

UIUX.md holds these 5 things and leaves out these 4:

- [YES] the rules the interface follows, each with its reason.
- [YES] the drawn flow of each story across the screens.
- [YES] the states, how urgent each one looks and which may interrupt the user.
- [YES] the colors, type and motion that carry meaning.
- [YES] the keyboard and accessibility.
- [NO] what the user does and why, which FEATURES holds.
- [NO] the guidelines the design must meet, which DESIGNS holds.
- [NO] the forks behind a screen, which `specs/decisions/` holds.
- [NO] a link to FEATURES, since FEATURES links to the flows here.

A writer follows these 12 rules:

- [MUST] list the screens in a table with a link to each page.
- [MUST] draw each flow as an ASCII diagram with the screens it passes in order and where it can fail.
- [MUST] link each flow to each page it passes.
- [MUST] rank the states by urgency so a minor state never looks like an error.
- [MUST] name the code that holds the numbers instead of copying them.
- [MUST] change the page of a screen in the same change when the screen changes.
- [NEVER] keep a story in FEATURES with no flow here.
- [NEVER] keep a screen with no page in `prototype/` or a page with no screen here.
- [NEVER] keep a second index of the pages, such as `prototype/index.html`.
- [NEVER] put more than one screen in a page.
- [NEVER] keep the options in a page once the user has picked one.
- [NEVER] write a rule with no reason, since it is broken the first time it gets in the way.

---

## You have it when

3 checks, and all must hold:

- A reader can open every page in `prototype/` from here.
- Every story in FEATURES has a drawn flow.
- Every page in `prototype/` shows what its screen says.

---

## Skeleton

````markdown
# UIUX

<how the product should feel to use, in a paragraph>

---

## Principles

<n> principles:

- **<a rule>**: <its reason>.

---

## Screens

| Screen | What it is for | Page | Features |
|---|---|---|---|
| <name> | <its job> | <a link to prototype/name.html> | <the features it serves> |

---

## Flows

---

### <the story, in a few words>

```
<screen> ──<action>──▶ <screen> ──<action>──▶ <screen>
                           │
                           └──<failure>──▶ <what the user sees>
```

---

## States

| State | How urgent | May interrupt |
|---|---|---|
| <state> | <rank> | <yes or no> |

---

## Visual language

<the colors, type and motion that carry meaning, and the code that holds their numbers>

---

## Access

<the keyboard and accessibility>
````
