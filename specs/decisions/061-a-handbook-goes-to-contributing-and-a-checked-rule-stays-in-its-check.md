# 061. A handbook goes to CONTRIBUTING.md, and a rule a check holds stays in the check

Decided: 2026-11-12

## The problem

The placement test sent every rule for how the work is done to `AGENTS.md`. On a diagram tool that file grew to 355 lines by 2026-11-12. The copy of *While you work* took 70 of them, and about 190 were a handbook: the commands, the tests, the benchmark rounds and the form of a commit. Every window loads `AGENTS.md`, so every window paid for the handbook, and the user found the file too complex to work from. Many of its lines also named a test that already held the rule.

## The choice

The placement test asks two questions before the one that names `AGENTS.md`. A rule that a test, a hook or a linter holds lives in that check. How to set up, run the checks and send a change lives in `CONTRIBUTING.md`, which joins a project once every change must pass checks, and `AGENTS.md` links to it. `AGENTS.md` keeps the read order, the layout, the copy of *While you work* and every other rule an agent must know before it acts.

## Not chosen

- Drop the copy of *While you work* and send each window to the skill: the reason of decision 032 (AGENTS.md keeps a copy of the rules that the host loads) still holds, since 4 of 6 compactions on an editor went on without the reread.
- A guide that makes `AGENTS.md` answer a fixed set of questions: the skill writes only part of `AGENTS.md`, and a guide would make it own the whole file.
- A size limit on `AGENTS.md`: a limit says when to cut and not where a line goes.

## Consequences

`CONTRIBUTING.md` now joins private projects too, where nobody from outside reads it. An agent reads the handbook only when it opens `CONTRIBUTING.md`, so a rule it must know before it acts stays in `AGENTS.md`. A rule moved into a check reaches the agent only when the check fails.
