# TODO

---

## ongoing

---

### [P2][DISCUSSION] Should the 36 decisions take the new format?

- description: The decisions in `specs/decisions/` are dated records with no tagged lines, so the new format would only add `---` lines and counts to them.
- created: 2026-11-15
- status: OPEN
- found: the scope of the pass that put the docs in the new format
- next: decide after the user has seen the other docs in the new format

---

### [P2][DISCUSSION] What else does the skill take from the run on a plugin?

- description: A session that ran the skill on a plugin proposed more than the way of working. 3 points are still open: a measure that may never get worse · a "not verified" line in each review finding · evidence the user keeps out of git. It also named four smaller findings on the start pass, which this item does not hold.
- created: 2026-11-17
- status: OPEN
- found: a talk with the user on 2026-11-17, which settled only the way of working
- next: the user picks the point to talk through first
- related:
  - [065: The skill fixes the docs and leaves the way of working to the user](specs/decisions/065-the-skill-fixes-the-docs-and-leaves-the-way-of-working-to-the-user.md)

---

### [P2][DISCUSSION] Where does a goal that fails later go?

- description: Decision 050 sends it to `TODO.md` as an `ISSUE`, and the ROADMAP guide says to write an issue in ISSUES. `TODO.md` has had no `ISSUE` type since issues moved to `ISSUES.md`.
- created: 2026-11-17
- status: OPEN
- found: a full read of the decisions on 2026-11-17
- related:
  - [050: ROADMAP keeps each checkpoint's goal results](specs/decisions/050-roadmap-keeps-each-checkpoints-goal-results.md)
  - [The ROADMAP guide](skills/what-we-build/references/ROADMAP.md)

---

### [P2][IDEA] Watch the tag order in lists that agents write

- description: In 2 of 2 trials with the new skill Haiku 5.5 put a `[MUST]` after a `[NEVER]` in the list of work rules. After the AGENTS guide gained a rule to sort every list by tag, 2 of 2 runs kept the order. Sonnet 5.5 kept it in its 1 run without that rule.
- created: 2026-11-15
- found: five runs on a small tool, at 0.02 to 0.28 dollars each

---

### [P2][IDEA] A hook forces the reread after a compaction

- description: A hook could make a compacted window read the docs again, while the skill itself stays Markdown only.
- created: 2026-11-13
- found: I1: A compacted window goes on without the reread, whose next steps held it until the docs stopped naming steps.
- related:
  - [I1: A compacted window goes on without the reread](ISSUES.md#i1-a-compacted-window-goes-on-without-the-reread)
  - [063: The docs say what the work is, and the session that does it decides how](specs/decisions/063-the-docs-say-what-the-work-is-and-the-session-that-does-it-decides-how.md)
