# Issues

## Summary

```
Issues
└── fix
    └── I1: A compacted window goes on without the reread
```

## I1: A compacted window goes on without the reread

- type: fix
- why: 4 of 6 compactions on an editor had no full read of a core doc in the next 40 tool calls, while `AGENTS.md` says to read every doc in the read order
- found: runs on an editor and a diagram tool from 2026-11-07 to 2026-11-10, where the diagram tool reread only after the user insisted
- touches: [F2.1: Keep the context while you work](features/F2-keeping-the-context.md#f21-keep-the-context-while-you-work)
- next:
  - compact a window on a new project and ask what was decided before it
  - a hook could force the reread, while the skill stays Markdown only
