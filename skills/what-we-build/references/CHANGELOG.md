# CHANGELOG.md

The changelog tells users what changed in each release, in words they understand. It is the doc people read before they upgrade.

---

## What is it

CHANGELOG.md holds this 1 thing and leaves out this 1:

- [YES] one section per version with its date, grouped by area.
- [NO] an ID or a link, since the reader knows none of the docs it points to.

A writer follows 1 rule and the tree below:

- [MUST] write from the user's side: what they can now do or what no longer breaks.

The changelog may meet 2 cases. Follow every branch that applies:

```
What happens in the project?
├── The project starts
│   └── give it an empty *Unreleased* section
└── A change is made
    ├── It does the work
    │   └── fill its entry in that same change
    └── It breaks something
        └── give its entry a before and an after
```

---

## You have it when

3 checks, and all must hold:

- A user can tell from it whether to upgrade, and what to change when they do.
- Every break has a before and an after.
- The *Unreleased* section holds the changes not yet released.

---

## Skeleton

```markdown
# Changelog

---

## Unreleased

---

## <X.Y.Z> — <YYYY-MM-DD>

---

### <area>

<what changed, from the user's side>
```
