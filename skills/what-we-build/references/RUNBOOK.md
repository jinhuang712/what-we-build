# RUNBOOK.md

RUNBOOK.md is for the person keeping a service running. It is read under pressure, so each procedure is short and exact.

---

## What is it

RUNBOOK.md holds these 5 things and leaves out these 2:

- [YES] deploy.
- [YES] rollback.
- [YES] monitoring.
- [YES] each alert and its response.
- [YES] who is on call.
- [NO] how to install it or set up for development, which INSTALL and CONTRIBUTING hold.
- [NO] a link to any doc but those specs.

A writer follows 1 rule:

- [MUST] link each alert to the spec of the part it concerns.

---

## You have it when

2 checks, and both must hold:

- Someone paged at night can act from the page alone.
- Every alert has a response and a point to escalate.

---

## Skeleton

```markdown
# Runbook

---

## Deploy

<how to deploy, or the script that does>

---

## Roll back

<how to roll back, or the script that does>

---

## Alerts

<each alert, what to do, and when to escalate>

---

## On call

<who, and how to reach them>
```
