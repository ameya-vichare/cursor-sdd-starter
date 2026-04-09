---
name: pr-checklist
description: >
  Run this before declaring any task complete or opening a PR. Every applicable item must pass.
  Invoke with @pr-checklist.
---

# PR Checklist

A task is **not complete** until every applicable section passes.
Work through each section in order. Fix failing items before proceeding.

---

## 0 — Self-Assessment

> "Would a staff engineer at a company shipping to millions of users approve this PR
> without requesting changes?"

If the honest answer is no — fix the issues first, then run this checklist.

---

## 1 — Architecture Compliance

```
[ ] Layer boundaries respected — no outer layer importing inner directly
[ ] All new dependencies injected via interfaces
[ ] DI/composition root is the only place concrete types are instantiated
[ ] No circular dependencies introduced
[ ] Module structure follows established conventions
[ ] No service locator pattern inside modules
```

---

## 2 — Correctness

```
[ ] Implementation matches all acceptance criteria in the spec
[ ] All error paths from the spec are handled
[ ] No silent failures — errors propagated or logged
[ ] No regression in existing functionality
```

---

## 3 — Tests

```
[ ] Every new public method has at least one test
[ ] Tests cover: happy path, error path, edge cases
[ ] All tests follow Given/When/Then format
[ ] All tests use mock/stub types — no real network/DB/filesystem
[ ] Test names follow project naming convention
[ ] Coverage did not drop
[ ] All tests pass locally
```

---

## 4 — Code Quality

```
[ ] No dead code committed
[ ] No commented-out code blocks
[ ] No TODO/FIXME without a linked ticket
[ ] No hardcoded secrets, credentials, or API keys
[ ] Names are clear and intention-revealing
[ ] Complex logic has a brief comment explaining *why*
```

---

## 5 — Security & Privacy

```
[ ] No PII in logs or analytics
[ ] No tokens/passwords/card info in logs
[ ] Credentials in secret manager / env vars — not in source
[ ] Input validation at system boundaries
[ ] No new secrets hardcoded in source
```

---

## 6 — Build & Lint Verification

```
[ ] Lint passes with zero errors
[ ] Build passes with zero errors
[ ] All tests pass
[ ] No new compiler/interpreter warnings
```

---

## 7 — PR Description Quality

```
[ ] What changed (1-2 sentence summary)
[ ] Why it changed (problem being solved)
[ ] How to test manually (step-by-step)
[ ] Link to ticket (if applicable)
[ ] Files intentionally NOT changed (if reviewer might wonder)
```

---

## Sign-Off

Once all sections pass:
```
PR Checklist: PASSED
Architecture: ok  Correctness: ok  Tests: ok  Security: ok  Build: ok
```

If any section was skipped with justification:
```
PR Checklist: PASSED (with exceptions)
Performance: DEFERRED — tracked in TICKET-XXX
```
