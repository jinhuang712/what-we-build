# 062. Agreed work that adds no capability lives in ISSUES.md

Decided: 2026-11-13

## The problem

`TODO.md` held issues, tasks, discussions and ideas in one list with no order. On a diagram tool the agreed work that was no feature sat in three places: `TODO.md`, the tasks of ROADMAP and review notes outside git. Work waiting there had no order, and the notes outside git never reached the next window. The user asked for one doc that holds such work, so that ROADMAP can put all of it in order.

## The choice

- `ISSUES.md` holds every piece of agreed work that adds no capability, each with an ID such as `I1`.
- An issue's type is the kind of commit it lands as, such as a fix, a refactor or a chore.
- ROADMAP puts every open issue in a checkpoint as it does every planned feature, so an issue carries no priority.
- A done issue leaves `ISSUES.md`, and its line in ROADMAP says what was done.
- `TODO.md` keeps only what nobody has agreed to do yet: discussions and ideas.

## Not chosen

- Issues and tasks in `TODO.md` as before: agreed work sits beside open questions, and nothing orders it.
- An issue tracker outside the repo such as GitHub Issues: every window needs the network and a tool to read it, and git does not hold it.
- Agreed work as ROADMAP tasks that describe it: ROADMAP would hold what the work is, while its guide keeps it to when and how far along.
- A done issue kept with a ✅: the doc would only grow, while git keeps the history and ROADMAP keeps the record.

## Consequences

A project gets one more doc from the start. A finished checkpoint's link to a done issue turns into a line of text. A report from a tracker outside the repo enters `ISSUES.md` once it is agreed.
