# 064. Definitions and rules carry their own tags, and a condition is drawn as a tree

Decided: 2026-11-14

---

## The problem

Decision 029 (A guide is written in tagged lines), which this one replaces, gave every guide four tags: `[YES]`, `[NO]`, `[MAYBE]` and `[WHEN]`. Three things went wrong in use:

- **Two jobs for one tag**: `[YES]` and `[NO]` said what a thing is and is not in the core idea of a guide, and what to do and never do in the work rules of SKILL.md and AGENTS.md.
- **A soft tag with two meanings**: `[MAYBE]` meant "allowed" in one place and "better" in another.
- **Conditions hidden in sentences**: 84 lines began with `[WHEN]`, and a reader could not see which cases branch from which.

The user asked for every doc to take the format of the reply rules they keep in their own output style, which draw a condition as a tree. Those rules use `[YES]` and `[NO]` for what to do and never do, so taking them as they are would keep the first problem.

---

## The choice

5 tags in 2 families:

| Family | Tag | Means |
|---|---|---|
| Definition | `[YES]` | what a thing is or holds |
| Definition | `[NO]` | what it is not or leaves out |
| Rule | `[MUST]` | required |
| Rule | `[NEVER]` | forbidden |
| Rule | `[BETTER]` | preferred, not required |

A list holds one family, and the sentence before it says which. Its tags run in the order of the table. `[WHEN]` and `[MAYBE]` are gone.

A condition is written by its size:

- **Three lines or more in one list**: a tree as deep as its cases nest, with the action under its case.
- **Reading a tree**: a reader follows every branch that applies, since several cases can hold at once.
- **One or two lines**: a `[MUST]` or `[NEVER]` sentence with the condition in it.
- **Two branches of one question**: a small tree.

SKILL.md and AGENTS.md each carry a legend of the 5 tags. The rest of the doc format follows the user's reply rules: a count before a list, a `---` line above every heading after the first, whole sentences, and `**Key**: Sentence.` for a key bullet. Four things stay as they were: links to file names, the meaning of ✅ as done, humor and emoji, and English as the language of the docs.

---

## Not chosen

- **Four tags as before**: `[YES]` would still do two jobs.
- **Two tags, as in the reply rules**: a definition and a rule would share `[YES]` again.
- **Every `[WHEN]` as a `[MUST]` sentence**: the condition stays inside the sentence, where a reader cannot see the branches.
- **A flat tree of one-line cases**: it is the old list with arrows, and the user asked for more depth.
- **A tree for every `[WHEN]`**: a tree of one case draws nothing.
- **One section for definitions and another for rules**: the decision it replaces turned it down, and the tags already tell the kind.

---

## Consequences

- **Rewriting**: the 84 `[WHEN]` and 10 `[MAYBE]` lines of the skill and AGENTS.md are rewritten (counted by `git grep`).
- **No count of kinds**: the check that a list holds two kinds of tag is gone, since a list of rules may hold only `[MUST]` lines.
- **One word with two meanings**: `[YES]` and `[NO]` read "is" and "is not" here and "do" and "never do" in the user's reply rules, so the legend sits in both files that carry rules.
- **Longer docs**: a tree is deeper than the list it replaces, as the 14 `[WHEN]` lines of AGENTS.md took 36 lines in a sample.
- **Untested**: no agent has run the new guides yet, so the skill is rewritten first and tried on a real project before the other docs follow.
