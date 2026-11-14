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

In every window the agent works from the docs and writes back into them at once. The skill starts only when you type `/what-we-build`, so these rules live in the project's `AGENTS.md` and the agent reads them whenever its window is new. It follows 21 cases:

- **Its window is new or was compacted**: It reads SKILL.md and every guide in full if the skill is installed, then each doc in the read order.
- **It needs to know where things stand**: It scans these: `ROADMAP.md` · `ISSUES.md` · `TODO.md` · `GOALS.md`.
- **It is about to change something**: It reads the doc that owns it first.
- **It works on a doc**: It reads and writes the doc itself and never hands it to a subagent.
- **It reads a doc**: In full, and never a script or a search in its place.
- **The work needs the code**: It may hand the code to a subagent.
- **It makes a choice the DECISIONS guide counts as one**: It writes the decision at once.
- **Work that adds no capability is agreed**: It writes the issue in `ISSUES.md` and puts it in a checkpoint at once.
- **A question stays open**: It adds it to `TODO.md` at once.
- **It changes a fact or a rule**: It searches the docs for what that now contradicts.
- **You say something a doc contradicts**: It says so before it acts.
- **It finds a contradiction**: It tells you and picks no side.
- **A change is done**: It updates `CHANGELOG.md` and the feature's status in the same change.
- **A todo or an issue is done**: It deletes it in the same change.
- **The work at hand is done and nothing is next**: It goes through `TODO.md` with you.
- **It changes something**: It checks what it touched against the rules.
- **A change lands**: Before it reports, it fixes what the change left behind in the docs and `TODO.md`.
- **A checkpoint ends or a release is near**: It checks the goals the checkpoint names.
- **A checkpoint ends**: It runs the skill's start pass if the skill is installed.
- **Something in the update tree happens**: It updates the docs the tree names in the same change, so a new requirement reaches the plan before the work starts.
- **You stop it**: It stops at once with all its agents.

- **Design**: [DESIGNS 2: The docs are the state](../DESIGNS.md#2-the-docs-are-the-state)
- **Why**:
  - [030: The main window reads and writes the docs](../specs/decisions/030-the-main-window-reads-and-writes-the-docs.md)
  - [052: A contradiction goes to the user](../specs/decisions/052-a-contradiction-goes-to-the-user.md)
  - [062: Agreed work that adds no capability lives in ISSUES.md](../specs/decisions/062-agreed-work-that-adds-no-capability-lives-in-issues-md.md)

**Stories** (3):

- An agent in a new window reads the docs in the read order, so it knows the project before it works.
- The agent reads each doc itself before a rewrite, so it learns the project instead of passing it to a subagent.
- You find the open items and the decisions written down at once, so nothing lives only in the window.

---

## F2.2: A wiki when others build on it

When other developers start to build on your project, often with their own agents, the source alone leaves them guessing how to use it. The agent tells you then that the project may need a wiki. What the wiki holds and where it lives is your call, and the skill gives it no guide.

**Stories** (1):

- You hear at the right time that the project may need a wiki, so the developers who build on it do not have to read the source.
