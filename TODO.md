# TODO

---

## ongoing

---

### [P1][DISCUSSION] SKILL.md is over its size limit

- description: The body of `SKILL.md` is 17097 bytes, about 5699 tokens, and the limit is 5000 tokens. The trees that replaced the `[WHEN]` lines made it longer.
- created: 2026-11-15
- status: OPEN
- found: the byte count after the five tags and the trees went in
- blocks: T4: A short skill, which stands at ❌ until this is settled
- next: the user picks between moving *While you work* into a new `AGENTS.md` guide, which frees about 4000 bytes, and raising the limit

---

### [P2][DISCUSSION] Should the 35 decisions take the new format?

- description: The decisions in `specs/decisions/` are dated records with no tagged lines, so the new format would only add `---` lines and counts to them.
- created: 2026-11-15
- status: OPEN
- found: the scope of the pass that put the docs in the new format
- next: decide after the user has seen the other docs in the new format

---

### [P2][IDEA] Watch the tag order in lists that agents write

- description: In a trial with the new skill, Haiku 5.5 put a `[MUST]` after a `[NEVER]` in one list of project rules, while Sonnet 5.5 kept the order in all three docs.
- created: 2026-11-15
- found: two runs on a small tool, at 0.04 and 0.28 dollars

---

### [P2][IDEA] A hook forces the reread after a compaction

- description: A hook could make a compacted window read the docs again, while the skill itself stays Markdown only.
- created: 2026-11-13
- found: I1: A compacted window goes on without the reread, whose next steps held it until decision 063.
- related: [I1: A compacted window goes on without the reread](ISSUES.md#i1-a-compacted-window-goes-on-without-the-reread)
