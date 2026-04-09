---
name: new-feature
description: >
  Entry point for any new feature. Collects a spec, classifies complexity, and routes
  to the right workflow. Invoke with @new-feature [description] or just @new-feature
  to be prompted for a spec.
---

# New Feature

## Step 0 — Get the Spec

Check whether input already contains a structured spec (has Goal, Constraints, What done looks like, What I'm NOT specifying sections). If it does, use it and skip to Step 1.

If input is empty or unstructured, ask for a spec in this format. For complex features, @prd-spec can enrich the spec with module impact, API contracts, and state design after you collect the basics.

```
## [Feature Name]

### Goal
[What you want to build — one short paragraph]

### Constraints
- [Hard rules, affected modules, tech choices]

### What done looks like
- [Observable outcome 1]
- [Observable outcome 2]

### What I'm NOT specifying
- [Things left to your judgment]
- NA ← if no intentional gaps
```

Do NOT proceed until the spec is provided. Do NOT infer a spec from a one-liner.

---

## Step 1 — Classify

Read the spec and classify. **Do not ask the user which route** — decide based on signals.

### Route A — Full Feature
Any of these signals:
- New screen, flow, or user-facing capability
- New module, service, or package
- New interface/protocol boundary
- 3+ files across different layers
- New API endpoint or data model
- Non-trivial state management
- Would take >1 hour

### Route B — Simple Task
ALL of these must be true:
- No new module, interface, or screen
- 1–2 existing files, purely additive
- No new API endpoint or data model
- Obvious path, no architectural decisions
- <30 minutes for a senior dev

**When in doubt → Route A.**

---

## Route B — Direct Implementation

1. Read all relevant files
2. Implement as described
3. Verify:
   - Build — zero errors
   - Tests — if logic changed
   - Lint — zero violations
4. Done

---

## Route A — Full Feature

### A1 — Ask Clarifying Questions
Only ask questions that BLOCK implementation. Don't ask about things you can decide.

### A2 — Architecture Check
Run through @architecture-guard checks:
- Which layer(s) does this touch?
- Any module boundary crossings?
- Any interface/contract changes?
- Any DI wiring changes?
- Any hard stops requiring team discussion?

If a hard stop is triggered, STOP and notify the user.

### A3 — Design and Plan

Produce these artifacts and append to the spec:

**A3.1 — HLD (High Level Design)**
Mermaid component diagram showing modules, boundaries, and relationships.

**A3.2 — LLD (Low Level Design)**
Mermaid class/interface diagram with state models and key method signatures.

**A3.3 — Data Flow**
Mermaid sequence diagram for the primary request/response path.

**A3.4 — Multiple Approaches** (only if needed)
If architecture rules don't fully determine the path AND two+ valid approaches exist with meaningful trade-offs → present options with pros/cons and a recommendation. Wait for user choice.

**A3.5 — Implementation Plan**
- Files to create (with layer classification)
- Files to modify
- Implementation order (interfaces first, DI wiring last)
- Build verification gate at each layer
- Test strategy

**STOP — present the plan and wait for user approval before writing any code.**

### A4 — Create PM Issues (if Linear/Jira configured)

Before writing any code, create issues in the PM tool:

1. **Create epic**:
   ```
   title: "[Epic] <feature name>"
   description: <plan summary + acceptance criteria>
   project/team: <configured project ID>
   state: Backlog
   priority: <1=Urgent | 2=High | 3=Normal | 4=Low>
   assignee: <developer who approved the plan, if known>
   ```

2. **Create subtasks** — one per implementation step:
   ```
   title: "<step title>"
   description: "Layer: <X>\nFiles: <list>\nAcceptance criteria:\n- <criteria>"
   parentId: <epic ID from above>
   state: Backlog
   priority: <inherit from epic>
   ```

3. **Set dependencies** — mark subtasks as `blockedBy` based on implementation order:
   - Interface/contract tasks block all implementation tasks
   - Implementation tasks block test tasks
   - Test tasks block review tasks

4. Record all issue IDs in `tasks/<feature-name>.md`.

**If no PM tool is configured**: skip steps 1–3. Create `tasks/<feature-name>.md` manually with the same subtask list as a plain checklist.

### A5 — Implement Layer by Layer

Follow the implementation order from A3.5. After each layer:
- Run build verification
- Update PM subtask status: `In Progress` when starting, `Done` when layer verified
- If build fails: fix before proceeding
- If blocked: update PM status to `Backlog` with BLOCKED comment, stop and report clearly

### A6 — Full Verification

Before declaring done:
- [ ] Lint — zero violations
- [ ] Build — zero errors
- [ ] Tests — all pass (new tests written for new logic)
- [ ] UI verified — if applicable (screenshot, browser, simulator)
- [ ] Run @code-review on your own changes
- [ ] Update epic status to `In Review` in PM tool (if configured)

### A7 — PR Checklist

Run @pr-checklist. Every applicable item must pass.

---

## Quick Reference — Deeper Skills

| Need | Skill |
|------|-------|
| Write or enrich a spec | @prd-spec |
| Architecture check | @architecture-guard |
| Create a new module | @module-creation |
| Write tests | @test-writing |
| Build/verify | @[tool]-verification |
| Debug a crash/bug | @debugger |
| Fix CI failures | @ci-fixer |
| Before PR | @pr-checklist |
| Code review | @code-review |
| Post-review refactor | @refactor |
| Work on a Linear/Jira ticket | @linear-do |
| Research platform/language APIs | @[lang]-researcher |
| Analyze a legacy codebase | @old-app-researcher |

---

## Rules That Apply to Both Routes

- Never declare done without a passing build and green tests
- Never skip tests after logic changes
- If blocked: stop, write the blocker clearly, do not thrash
