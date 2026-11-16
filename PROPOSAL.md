# what-we-build — Proposal

> Keep a project's context in docs.

---

## In short

You build a project with a coding agent over many weeks. On day one you agree on what to build and why. Some weeks later the agent is writing code for a project you no longer recognize.

Nothing was built badly. The context was lost: what you decided and why.

what-we-build keeps that context in docs, made with you through discussion. Each doc answers one question, so every fact has one home. The docs are the frame of the work, and how you work inside it stays yours.

---

## Why it should exist

Building is no longer the hard part. An agent implements almost anything it is told, and fast. What goes wrong is the context around the work.

---

### Pain points

The first five come from one real project built with coding agents over two weeks. The rest come from building this skill.

---

#### Every fact in several places

"What we will not build" was written in five docs:

- The philosophy.
- The goals.
- The features.
- The roadmap.
- The command reference.

A change to it had to be made five times, and it never was.

---

#### Docs that tire the reader

Two docs tired the reader:

| Doc | Size | What filled it |
|---|---|---|
| Design | 489 lines | every detail of every part |
| Roadmap | 273 lines | build logs like "Checked headless…" |

---

#### Goals that are wishes

Two goals:

> Launches quickly.

> Answered with one search, most of the time.

Neither goal can be checked.

---

#### Principles that are features

Four of ten principles restated goals. Others named parts of the screen.

---

#### Agents that agree too fast

Asked to discuss a design, the agent started writing files. The user had to stop it:

> dont be eager to implement it first

---

#### Agents that do not record

A rule said to write a changelog entry with every change. The agent forgot it twice in one window. What an agent records has no fixed shape, so nobody can say where it went.

---

#### Docs patched until nobody can read them

A doc was edited in twenty small patches. It lost its shape, and no person could read it. The agent reading it got lost too.

---

#### Context lost to the window

Past about 600K tokens the agent grew confused. Then the window was compacted, and the decisions in it were gone. The next window did not know what the last one had been doing.

---

#### Docs not read

It went in 4 steps:

1. A requirement was agreed and written down.
2. The code came out a different shape.
3. Asked about it, the agent searched for a long time.
4. It found the doc and said the doc was right.

---

#### Rules read as choices

Four runs wrote docs with a guide at hand, and 3 things went wrong:

- None numbered its items until the user asked.
- They linked specs to each other, and one replaced the links with plain-text pointers once told to stop.
- They read the guides only when told to, and some handed them to a subagent.

---

#### A gate at every change

The skill told the agent to show every change and to settle nothing alone. In a run on a plugin on 2026-11-17 the user rejected four such rules in one day and wrote their own way in their place:

> The user gives the direction, and the agent settles the details and reports afterwards.

A user who reads every line has no attention left for the direction.

---

#### Work from git alone

An agent in a new window read the file tree and the log. They said what changed and not why. It continued the last change with no way to know whether it was right.

**The result**: The work drifts away from what was agreed.

---

## Why now

Agents changed what is cheap and what gets lost, in 4 ways:

| Before agents | With agents |
|---|---|
| few docs that are slow to write | a whole doc set in one go |
| each line decided by the author | each gap filled with a guess |
| a project in a few heads | a project across many forgetful windows |
| slow drift | a little more in a new place each window |

---

## The idea

**Keep the project's context in docs, and give each fact one home.**

Each doc answers one question, such as why the project was started or what is still open. A reader always knows where to look, and a change is made in one place. The agent writes the docs with the user and reads them before it works.

---

## What we want

7 wants:

- **Direction before detail**: The docs run from why to when, and each detail links up to the direction it follows.
- **One home for every fact**: Each doc answers one question, and a placement test places each new fact.
- **Context that outlives the window**: What is decided goes into a doc at once.
- **Docs a person can read**: Each doc follows its guide and is re-read in full before any edit.
- **An agent that reads before it works**: The project's `AGENTS.md` names the read order.
- **Goals that can be checked**: Each goal has a check, and a number nobody knows yet stays open.
- **A way of working that is yours**: The skill fixes the docs and leaves who settles what to you.

---

## What we don't want

3 things the project refuses to become:

- **A faster way to get confident text**: Asking the agent directly already gives that.
- **A form to fill in**: Templates and fixed questionnaires produce answers, not decisions.
- **Something that runs on its own**: The talk needs your full attention, so it starts when you type it.

---

## Who it is for

It is for developers who build a project with a coding agent over many weeks and want its context kept. The first user is the author.

---

## Risks

6 risks:

- **The user wants the docs and not the talk**: The skill writes each point into its doc as soon as it is settled, and every choice comes with a recommendation.
- **The agent settles what the user would not accept**: The agent tells the user what it settled on its own, and each detail links up to its direction.
- **Too many docs for a small project**: The agent picks the docs a project needs, and the user decides.
- **The skill itself grows too long**: `SKILL.md` has a size limit and the detail lives in the guides.
- **The docs fall behind the work**: The agent updates the owning doc in the change that does the work.
- **The agent reads a rule as a choice**: Every rule is a plain yes or no, and the agent reads every guide in full before it touches a doc.
