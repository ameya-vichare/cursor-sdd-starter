---
name: prd-spec
description: >
  Feature spec creation and enrichment. Triggered by @new-feature or when asked to write/create
  a spec. Developer provides lightweight spec — Cursor enriches into a full spec and proceeds
  to planning. Output goes to docs/specs/<feature-name>.md.
  Invoke with @prd-spec.
---

# PRD & Spec Creation

The spec is the contract between product intent and implementation. All downstream work
(implementation, testing, review) uses the spec's acceptance criteria as ground truth.

---

## Developer Input Format

```markdown
## [Feature Name]

### Goal
[What it does and why — 2-4 sentences]

### Constraints
- [Hard rules — architecture, tech choices, affected modules]

### What done looks like
- [Verifiable acceptance criteria]

### What I'm NOT specifying
- [Things left to judgment]
```

Developers specify the *what* and *constraints*. Cursor decides the *how*.

---

## Enrichment Process

After receiving the lightweight spec, enrich immediately (no approval wait):

1. Read project-conventions.mdc — check architecture invariants
2. Add to the spec:
   - Module classification and layer
   - Interface/contract boundary
   - Proposed state model(s)
   - API contract (if applicable)
   - Open questions (flag ambiguities — don't block, just note)
3. Save to `docs/specs/<feature-name>.md`
4. Proceed to planning (A3 in @new-feature)

---

## Feature Spec Template

```markdown
# Feature Spec: <Feature Name>

**Status**: Draft | In Review | Approved | In Progress | Complete
**Priority**: P0 | P1 | P2
**Ticket**: PROJ-XXX
**Last Updated**: YYYY-MM-DD

## Overview

**User Story**: As a [persona], I want [goal] so that [reason].

**Acceptance Criteria** (numbered):
1. Given [precondition], when [action], then [result]
2. Given [precondition], when [action], then [result]
3. [Error state]: Given [error], user sees [message] with [action]

## User Flow

**Entry point**: [how user gets here]
**Happy path**: step-by-step
**Error states**: handling for each

## API Contract (if applicable)

| Field | Value |
|-------|-------|
| Endpoint | `GET /api/v1/...` |
| Auth | Yes / No |
| Cache | Yes (TTL) / No |

## State Design

State model and persistence approach.

## Module Impact

| Question | Answer |
|----------|--------|
| New module? | Yes / No |
| Layer | Domain / Data / Presentation |
| Existing modules modified | [list] |
| Interface changes? | Yes / No |

## Test Plan

1. test scenarios listed
2. manual verification steps

## Definition of Done
- [ ] All acceptance criteria met
- [ ] Build passes, tests pass, lint passes
- [ ] Tasks recorded in tasks/<feature>.md
```

---

## Invocation

- **Triggered by @new-feature (Step 0)**: When a user provides a lightweight spec via `/new-feature`, @new-feature automatically chains to @prd-spec for enrichment before planning.
- **Standalone**: Use `@prd-spec` directly when you want to write or enrich a spec without starting the full feature workflow yet — e.g., for upfront planning, backlog grooming, or pre-sprint spec review.
- **After enrichment**: Control returns to @new-feature at Step A1 (Clarifying Questions) → A2 (Architecture Guard) → A3 (Design).

---

## docs/ Structure

```
docs/
├── PRD.md                    ← product vision (one file)
├── specs/
│   └── <feature-name>.md    ← one spec per feature (kebab-case)
└── decisions/
    └── ADR-XXX-title.md     ← architecture decision records
```
