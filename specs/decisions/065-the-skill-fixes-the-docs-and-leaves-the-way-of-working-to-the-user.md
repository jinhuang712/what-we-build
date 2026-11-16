# 065. The skill fixes the docs and leaves the way of working to the user

Decided: 2026-11-17

---

## The problem

`SKILL.md` held rules for how the user and the agent work together. The agent showed every change before a commit, settled nothing before a talk, added nothing the user had not agreed and stayed on a doc until the user ended the talk. The start pass ran before any talk and waited for one approval. Each rule put the user at a gate.

In a run on a plugin on 2026-11-17 the user rejected four of these rules in one day and wrote their own way in `AGENTS.md`: the user gives the direction, and the agent settles the details and reports afterwards. The user named the worst case as reading every line of every change, since their attention then goes to the details.

---

## The choice

The skill fixes the frame and sets no way of working:

- **The frame**: What each doc holds, how it is written and how the docs link stay hard rules.
- **The way of working**: Who settles what, when the user sees a change and what comes first are the user's.
- **Its home**: A way the user stated goes in the project's `AGENTS.md`, and the agent's style sets the rest.
- **The direction**: The docs still run from the direction to the detail, and each detail links up to the direction it follows.
- **What the agent owes**: It names what is open, tells the user what it settled on its own and proves each doc it calls done.

7 rules leave `SKILL.md`:

- Let the user decide.
- Never settle or write down anything before you have talked it through.
- Never add a feature, a goal or a rule the user has not agreed to.
- Never move on to code, another doc or another topic before the user ends the talk.
- Show the user every change before you commit it.
- Never take approval from anyone but the user.
- Never take agreement on a direction as approval of a change.

The start pass no longer comes before any talk and no longer asks for approval.

---

## Not chosen

- **The gates as the default, for each project to reject**: decision 040 (A rule holds unless the user rejects it) already allowed that, and the user met every gate before they rejected it.
- **Presets to pick from**: a preset for the direction and one for every line are more rules to keep, and two users would not pick from the same list.
- **"The user gives the direction" as a rule of the skill**: it is one user's way, and another user wants to settle the details.
- **No push back and no proof either**: neither puts a gate before the user, and without them a doc holds what nobody weighed or checked.

---

## Consequences

- **A detail the user would not accept**: an agent may now write one, and the user learns of it from what the agent tells them.
- **Old failures may return**: the gates answered agents that ran ahead of the talk or wrote a point down as soon as it was said.
- **One run only**: no project has run the skill without the gates, apart from the plugin whose `AGENTS.md` set four of them aside.
- **Older decisions**: the 5 decisions that named a gate lose those lines.
