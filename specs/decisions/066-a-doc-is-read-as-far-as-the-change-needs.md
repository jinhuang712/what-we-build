# 066. A doc is read as far as the change needs

Decided: 2026-12-03

---

## The problem

The rules for reading were written for a pass that writes the docs, and `AGENTS.md` carried them into every change. A code change of two lines updates `CHANGELOG.md` and a feature's mark, and before it touched either doc the agent read the skill and every guide, about 81000 bytes, then each doc in full. The user called the work slow twice in one day on a Go monorepo of 4 product lines and asked for the cause to be measured. 4 numbers from 4 days and 179 turns there:

- **Reading**: docs took 55% of the tool output that entered the window, and code took 6%.
- **Writing**: work on the docs took 39% of what the agent wrote, and code took 27%.
- **Commits**: 69 of 200 changed only docs.
- **The window**: it reached 320000 to 920000 tokens and was compacted 12 times, for 75 to 196 seconds each.

One feature list there was 108207 bytes, so a status mark cost a read of all of it. The reread after a compaction was rarely the cause: 3% of the doc reads fell in the 10 minutes after one.

---

## The choice

A doc is read as far as the change needs, in 4 cases:

- **Writing or restructuring a doc**: the skill, every guide and the doc in full as [034: The rules for a doc are hard and every guide is read at the start](034-hard-rules-and-every-guide-read.md) holds.
- **A small edit**: the doc's outline and the section it changes, when the edit is a mark or one item.
- **A new or compacted window**: `AGENTS.md` and the docs of the read order the task needs.
- **Finding**: a search may find where an idea appears, and never stands in for reading what it changes.

The user also asked on 2026-12-03 that ROADMAP be kept actively, so a rule of its own updates ROADMAP in the same change whenever work is agreed, starts or lands. A lighter read must not let the plan fall behind.

A doc still goes to no subagent, as [030: The main window reads and writes the docs](030-the-main-window-reads-and-writes-the-docs.md) holds.

---

## Not chosen

- **A size limit that splits every large doc**: it adds a rule before the lighter read has been measured, and it may come after.
- **Docs read by a subagent**: the main window would learn nothing of the project, the reason for 030.
- **The rules as they were**: the cost fell on every change, and most changes edit one line of a doc.

---

## Consequences

- **A small edit can miss a guide's rule**: the agent sees the doc's form in the section it edits and not in the guide.
- **Another place of the same idea**: a small edit finds it by a search, where the full read found it by reading.
- **Measured later**: the share of doc reading in a run's window is checked again on a project after this release.
- **Older decisions**: 030 and 034 keep their reasons and hold for writing a doc.
