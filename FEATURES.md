# Features

What what-we-build does today, and what it will and won't do. Each feature is described from the user's side: what you type, what you see and what you decide.

Status: ✅ built · 🚧 built, with a gap named beside it · ❔ claimed and not yet run · ⬜ planned. A ✅ says the skill holds the rule that asks for it. Whether it works on a real project is checked in ROADMAP and GOALS.

---

## Summary

```
Features
├── ✅ F1: Writing the docs with you — the skill starts from your folder and talks each doc through with you
│   ├── ✅ F1.1: Start from where the project is — what the folder holds decides where the talk begins
│   │   ├── ✅ F1.1.1: Start from an idea or from code — no docs yet
│   │   ├── ✅ F1.1.2: Start from docs the skill did not write — read as material and never as truth
│   │   └── ✅ F1.1.3: Start from docs an older skill wrote — every item judged again
│   ├── ✅ F1.2: Agree the doc set — you agree the docs and the agent writes AGENTS.md
│   │   ├── ✅ F1.2.1: Pick the docs — the core docs and the optional ones whose condition holds
│   │   └── ✅ F1.2.2: Set up AGENTS.md — the rules every new window reads
│   ├── ✅ F1.3: Talk each doc through — discuss, brainstorm or decide with a recommendation
│   ├── ✅ F1.4: Push back — the agent says what does not fit and why
│   ├── ✅ F1.5: See the proof — every doc is checked before it is called done
│   ├── ✅ F1.6: Resume — you stop at any point and pick up later
│   │   ├── ✅ F1.6.1: Pick up an unfinished doc set — the agent tells you where the work stands
│   │   └── ✅ F1.6.2: Find the docs that fell behind — the agent compares a finished doc set with the work
│   └── ✅ F1.7: Put every doc in the format — one pass at each start
├── ✅ F2: Keeping the context — the docs stay true as the work goes on
│   ├── ✅ F2.1: Keep the context while you work — the agent reads the owning doc first and records at once
│   └── ✅ F2.2: A wiki when others build on it — the agent tells you when the project may need one
└── ✅ F3: Getting the docs — the docs a project needs, each with a guide
    ├── ✅ F3.1: The core docs — the docs most projects start with
    ├── ✅ F3.2: Docs that join later — the recommended docs and the ones a project grows into
    ├── ✅ F3.3: A guide per doc — what each doc owns and what it leaves out
    ├── ✅ F3.4: A default layout — the reasons at the root with specs/ and plan/ beside them
    └── ✅ F3.5: Wording rules — short bullets and one name per thing
```

---

## Groups

3 groups:

- [F1: Writing the docs with you](features/F1-writing-the-docs-with-you.md)
- [F2: Keeping the context](features/F2-keeping-the-context.md)
- [F3: Getting the docs](features/F3-getting-the-docs.md)

---

## Not planned

11 things the skill will not do:

- **A way of working**: Each user works another way, so the skill sets no gate between you and the agent ([065: The skill fixes the docs and leaves the way of working to the user](specs/decisions/065-the-skill-fixes-the-docs-and-leaves-the-way-of-working-to-the-user.md)).
- **Wording rules for other languages**: The rules are written for English docs.
- **Starting on its own**: The talk needs your full attention.
- **Drafting without a conversation**: Text nobody decided is the problem the skill exists to solve.
- **A fixed questionnaire or template**: Fixed questions fill forms while decisions come from a conversation.
- **More docs than the project needs**: Only a doc with a job gets kept true.
- **Choosing how a product should feel**: That is the user's call, and the skill records the user's words when they bring them.
- **Writing or shaping a wiki**: What it holds depends on the project, so the skill only says when one may be needed ([F2.2: A wiki when others build on it](features/F2-keeping-the-context.md#f22-a-wiki-when-others-build-on-it)).
- **A whole `AGENTS.md`**: The skill recommends only 5 things: the read order · the layout · the legend of the 5 tags · the work rules · the way of working you stated, since Claude Code's `/init` writes the rest from the code.
- **Standard texts such as LICENSE**: They need a choice of a standard text, not a discussion.
- **Scripts that check the docs**: The skill is Markdown only, so a reader checks the links and the facts ([037: The skill is written for any agent](specs/decisions/037-the-skill-is-written-for-any-agent.md)).
