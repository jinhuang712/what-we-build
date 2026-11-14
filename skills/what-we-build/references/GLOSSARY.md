# GLOSSARY.md

The glossary fixes the project's words: one name per thing, each with its meaning. It stops two words from naming one thing. That is how docs and code start to disagree.

---

## What is it

GLOSSARY.md holds this 1 thing and leaves out this 1:

- [YES] the project's terms.
- [NO] a link to another doc, since the docs that use a term link to it.

A writer follows these 4 rules:

- [MUST] pick one name and record the losing synonyms so search still finds them.
- [MUST] define each term so a newcomer understands it.
- [MUST] start the glossary when the first doc is written, and add terms as they appear.
- [MUST] give the name in today's code too when it differs, until the code catches up.

---

## Term

A term is these 3 things and is not these 2:

- [YES] a word with a meaning of its own in the project, such as *Hook* or *Subagent* in Claude Code.
- [YES] a word two people might name differently.
- [YES] a type name, when users meet the thing by that name.
- [NO] an ordinary word in its ordinary sense, such as *file*.
- [NO] every type in the code.

---

## You have it when

3 checks, and all must hold:

- No two words name one thing.
- Every term has a meaning a newcomer understands.
- A reader of the code can find each term by the name the code uses.

---

## Skeleton

```markdown
# Glossary

<each term with its meaning, its losing synonyms and its name in code if different>
```
