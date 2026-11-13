# 063. The docs say what the work is, and the session that does it decides how

Decided: 2026-11-13

## The problem

On a diagram tool, the issues and the roadmap's tasks carried steps written ahead of the work, such as "first the arrays as objects, then the errors apart from the columns". 14 of the 23 `next` lines of its 67 issues were such steps or an order between issues, and 5 of the 8 `Next` lines of its roadmap's open tasks were steps too. One issue's reasons had grown into a log of its progress. A step written before the code moves misleads the session that builds, since the agent believes what it reads. The user wants the roadmap to list all the work and the docs to say what each piece is, while how it is built stays with the session that does it.

## The choice

- ROADMAP lists every piece of work, so a session that reads it knows what comes next.
- FEATURES and ISSUES say what each piece is and why, and never the steps to build it.
- The session that does a piece reads the code then and decides how.
- A spec describes a part as it is built, and never a part before it is built.
- An issue's `next` names what the work waits on, such as a decision of the user.
- A choice between ways that each hold up is still the user's, and it becomes a decision.

This carries the skill's own stance into a project's plan: a rule says what the work must be and leaves how to do it to the model.

## Not chosen

- The steps written into an issue or a task when it is agreed: they go stale as the code moves, and the docs grow into a log.
- A plan of the steps in a doc of its own: it is one more doc to keep true, and it goes stale the same way.
- A spec drafted first that guides the code: it is such a plan under another name, which the user ruled out on 2026-11-13.

## Consequences

What a session learned about how to build a piece leaves the docs unless it is a decision, and git keeps it. A session that takes a piece reads the code first, which costs the time a written plan would save while the plan still holds.
