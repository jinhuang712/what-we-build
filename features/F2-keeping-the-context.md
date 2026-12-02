# F2: Keeping the context

```
F2: Keeping the context
├── F2.1: Keep the context while you work — the agent reads the owning doc first and records at once
└── F2.2: A wiki when others build on it — the agent tells you when the project may need one
```

Once the docs are written, they stay true while the work goes on in later windows. The rules that keep them true live in the project's `AGENTS.md`, so they reach a window that never loaded the skill.

- **Stance**: [What should a project manage?](../PHILOSOPHY.md#what-should-a-project-manage)

---

## F2.1: Keep the context while you work

In every window the agent works from the docs and writes back into them at once. The skill starts only when you type `/what-we-build`, so these rules live in the project's `AGENTS.md` and the agent reads them whenever its window is new. It meets 23 cases. It follows every branch that applies, since several can hold at once:

```
What does the agent meet?
├── Its window is new or was compacted
│   └── it reads AGENTS.md, then the docs of the read order the task needs
├── It needs to know where things stand
│   └── it scans these: `ROADMAP.md` · `ISSUES.md` · `TODO.md` · `GOALS.md`
├── It works on a doc
│   ├── It is about to change something
│   │   └── it reads the doc that owns it first
│   ├── It writes or restructures the doc
│   │   └── it first reads SKILL.md and every guide if the skill is installed, and the doc in full
│   ├── It makes a small edit, such as a mark or one item
│   │   └── it reads the doc's outline and the section it changes, never only what a search found
│   ├── It reads and writes the doc
│   │   └── it does so itself and never hands the doc to a subagent
│   └── The work needs the code
│       └── it may hand the code to a subagent
├── A doc and something disagree
│   ├── You say something a doc contradicts
│   │   └── it says so before it acts
│   └── It finds a contradiction
│       ├── it tells you
│       └── it picks no side
├── It changes something
│   ├── It makes a choice the DECISIONS guide counts as one
│   │   └── it writes the decision at once
│   ├── It changes a fact or a rule
│   │   └── it searches the docs for what that now contradicts
│   ├── It touches something
│   │   └── it checks what it touched against the rules
│   ├── Work is agreed, starts or lands
│   │   └── it updates `ROADMAP.md` in the same change
│   ├── Work that adds no capability is agreed
│   │   └── it writes the issue in `ISSUES.md` and puts it in a checkpoint at once
│   ├── A question stays open
│   │   └── it adds it to `TODO.md` at once
│   ├── A change is done
│   │   └── it updates `CHANGELOG.md` and the feature's status in the same change
│   ├── A todo or an issue is done
│   │   └── it deletes it in the same change
│   ├── Something in the update tree happens
│   │   └── it updates the docs the tree names in the same change, so a new requirement reaches the plan before the work starts
│   └── A change lands
│       └── before it reports, it fixes what the change left behind in the docs and `TODO.md`
├── A piece of work ends
│   ├── The work at hand is done and nothing is next
│   │   └── it goes through `TODO.md` with you
│   └── A checkpoint ends or a release is near
│       ├── it checks the goals the checkpoint names
│       └── A checkpoint ends
│           └── it runs the skill's start pass if the skill is installed
└── You stop it
    └── it stops at once with all its agents
```

- **Design**: [DESIGNS 2: The docs are the state](../DESIGNS.md#2-the-docs-are-the-state)
- **Why**:
  - [030: The main window reads and writes the docs](../specs/decisions/030-the-main-window-reads-and-writes-the-docs.md)
  - [052: A contradiction goes to the user](../specs/decisions/052-a-contradiction-goes-to-the-user.md)
  - [062: Agreed work that adds no capability lives in ISSUES.md](../specs/decisions/062-agreed-work-that-adds-no-capability-lives-in-issues-md.md)
  - [066: A doc is read as far as the change needs](../specs/decisions/066-a-doc-is-read-as-far-as-the-change-needs.md)

**Stories** (3):

- An agent in a new window reads the docs in the read order, so it knows the project before it works.
- The agent reads each doc itself before a rewrite, so it learns the project instead of passing it to a subagent.
- You find the open items and the decisions written down at once, so nothing lives only in the window.

---

## F2.2: A wiki when others build on it

When other developers start to build on your project, often with their own agents, the source alone leaves them guessing how to use it. The agent tells you then that the project may need a wiki. What the wiki holds and where it lives is your call, and the skill gives it no guide.

**Stories** (1):

- You hear at the right time that the project may need a wiki, so the developers who build on it do not have to read the source.
