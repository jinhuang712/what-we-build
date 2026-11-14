# TODO

---

## ongoing

---

### [P2][DISCUSSION] Should the 35 decisions take the new format?

- description: The decisions in `specs/decisions/` are dated records with no tagged lines, so the new format would only add `---` lines and counts to them.
- created: 2026-11-15
- status: OPEN
- found: the scope of the pass that put the docs in the new format
- next: decide after the user has seen the other docs in the new format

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
