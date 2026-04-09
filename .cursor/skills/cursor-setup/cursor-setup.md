---
name: cursor-setup
description: >
  Interactive project setup wizard. Invoke with @cursor-setup on any project (new or existing)
  to scan the codebase, ask clarifying questions, install tools, and generate a complete Cursor
  configuration — rules, skills, and conventions tailored to your stack.
---

# Cursor Setup — Interactive Project Configuration

**Model**: Use the most capable model available for this setup — it requires deep reasoning about architecture and conventions.

---

## Phase 0 — Codebase Discovery

Before asking anything, scan the project silently:

1. **File inventory**: List top-level files and directories. Count source files by extension (exclude node_modules, .build, vendor, dist, __pycache__, .gradle, Pods, _build, deps, .mix).
2. **Platform detection** — identify language, framework, build system:

| Signal | Platform |
|--------|----------|
| *.swift, .xcodeproj/.xcworkspace, Package.swift (no AndroidManifest) | iOS / macOS (Swift) |
| *.kt, build.gradle(.kts), AndroidManifest.xml | Android (Kotlin) |
| *.kt + kotlin-multiplatform in build.gradle | Kotlin Multiplatform (KMP) |
| *.ts/*.tsx + react-native/expo in package.json | React Native / Expo |
| *.ts/*.tsx + react/next/vue/angular/svelte in package.json | Frontend (TypeScript) |
| *.js/*.jsx + react/next/vue/angular/svelte in package.json | Frontend (JavaScript) |
| *.ts + express/fastify/nestjs/hono in package.json | Backend Node.js |
| *.js + express/fastify in package.json (no *.ts) | Backend Node.js (JavaScript) |
| *.py + requirements.txt/pyproject.toml/manage.py/app.py | Python |
| *.go + go.mod | Go |
| *.rs + Cargo.toml | Rust |
| *.java + pom.xml/build.gradle (no AndroidManifest) | Java |
| *.scala + build.sbt/pom.xml | Scala |
| *.dart + pubspec.yaml | Flutter/Dart |
| *.cs + *.csproj/*.sln | C# (.NET) |
| *.rb + Gemfile | Ruby |
| *.php + composer.json | PHP |
| *.ex/*.exs + mix.exs | Elixir |
| *.c/*.cpp/*.h + CMakeLists.txt/Makefile | C/C++ |
| *.zig + build.zig | Zig |
| Multiple languages detected | Full-stack / Polyglot (ask user) |

3. **Codebase maturity**: count total source files
   - <20 → greenfield
   - 20–200 → early-stage
   - 200+ → established

4. **Existing config**: check for `.cursor/`, `.cursorrules`, linter configs, CI configs, test directories, `.gitignore`. **Do not use README.md for context** — it describes the starter kit template, not the user's project.
5. **Git state**: is this a git repo? Existing branches?

Present findings to the user:
```
Here's what I found:
- Platform: [language] / [framework] / [build system]
- Codebase: [greenfield/early-stage/established] ([N] source files)
- Existing Cursor config: [yes/no]
- Testing: [framework or "none detected"]
- Linting: [tool or "none detected"]
- CI/CD: [provider or "none detected"]
```

---

## Phase 1 — Clarifying Questions

Ask questions **one at a time** — wait for the user's answer before asking the next. Skip questions where discovery already answered them. Adapt wording to the detected platform.

### Always ask:
1. **"What is this project?"** — 2-3 sentence description of the product/service
2. **"Do you use a project management tool?"** — Linear, Jira, or none
3. **"What's your build, test, and lint setup?"** — If detected, confirm: "I detected [X] — correct?"

### For existing codebases (>20 files):
4. **"What's your primary goal?"**
   - (a) Improve code quality and engineering practices over time
   - (b) Ship features fast
   - (c) Both — quality on critical paths, speed elsewhere
5. **"Are you rebuilding from a legacy codebase?"** — If yes, where is the old code? (enables @old-app-researcher skill)

### For greenfield (<20 files):
4. **"What's your approach?"**
   - (a) Scalable and modular from day one — clean architecture, clear boundaries
   - (b) Start simple, refactor as patterns emerge
   - (c) In between
5. **"Solo developer or team?"**

### Platform-specific (ask only if not obvious):
- **Mobile (iOS)**: SwiftUI or UIKit? Min iOS version? State management approach?
- **Mobile (Android)**: Compose or XML? Min API level? Architecture Components or custom?
- **Kotlin Multiplatform**: Which targets? Shared UI (Compose Multiplatform) or native UI per platform?
- **React Native / Expo**: Expo managed or bare? Navigation library? State management?
- **Frontend**: State management? (Redux, Zustand, Pinia, signals, etc.) SSR or SPA? Styling?
- **Backend (Node/Python/Java/Scala)**: Database? ORM? Auth approach? REST or GraphQL?
- **PHP**: Framework? (Laravel, Symfony) API or full-stack (Blade/Livewire/Inertia)?
- **Elixir**: Phoenix or plain OTP? LiveView or API-only? Database?
- **Go**: Standard `net/http` or framework? (Gin, Echo, Fiber, Chi) DI approach?
- **Rust**: Async runtime? (Tokio, async-std) Web framework? (Axum, Actix, Rocket) ORM?
- **C/C++**: Build system? (CMake, Bazel, Make) Testing framework? (GTest, Catch2)
- **Scala**: Framework? (Play, http4s, ZIO HTTP) Effect system? Build tool?
- **Zig**: Application type? Build system config?
- **Flutter**: State management? (Riverpod, Bloc, Provider)
- **Full-stack**: Monorepo or separate repos? Shared types?

### Architecture:
6. **"Any specific patterns to enforce?"** (MVVM, Clean Architecture, Hexagonal, etc.)
   - If blank, recommend based on platform:
     - iOS/Android/Flutter → MVVM + Clean Architecture (Domain/Data/Presentation)
     - Kotlin Multiplatform → shared domain + data layer; platform-native presentation
     - React Native / Expo → feature-based modules, navigation layer, state management
     - Frontend → feature-based modules with state management layer
     - Backend (Node/Python/Java) → layered (Controller → Service → Repository) or hexagonal
     - PHP (Laravel) → MVC with Service layer; Repositories for complex queries
     - Elixir (Phoenix) → context-based (Phoenix Contexts as bounded domains)
     - Go → package-per-feature with explicit interfaces; no global state
     - Rust → module-per-domain, trait-based abstractions, error types per domain
     - Scala → functional layers (HTTP → Service → Repository) with effect types
     - C/C++ → header/source separation, RAII, no global mutable state
     - Zig → explicit allocators, error unions, no hidden control flow

After all questions are answered, summarize understanding and confirm before proceeding.

---

## Phase 2 — Tool Installation

### 2a — Context7 (always recommend)
```
I'd like to install Context7 — it gives me real-time documentation for your libraries
and frameworks so I write more accurate, up-to-date code.

Please run:  npx ctx7 setup
```
Wait for confirmation. After install, **use Context7 throughout the remaining phases** to look up current best practices for the user's framework and language version.

### 2b — Platform-specific MCP tools
Based on detected platform, suggest relevant tools in a batch:

| Platform | Tool | Purpose | When to suggest |
|----------|------|---------|----------------|
| iOS | XcodeBuildMCP | Build, test, screenshot | Always for iOS |
| All | Linear MCP | Ticket management | If user has Linear |
| All | Figma MCP | Design reference | If user mentions design |
| Frontend | browser-tools-mcp | Browser testing | If UI project |

For each tool the user agrees to, provide the install command. MCP tools in Cursor are configured via `.cursor/mcp.json`. Help the user set this up.

### 2c — Git init
If no git repo detected, ask: "Can I initialize a git repo here?"

---

## Phase 3 — Write PRD.md

Using the user's project description, write `docs/PRD.md`:

```markdown
# [Project Name] — Product Requirements Document

**Status**: Draft
**Last Updated**: [today's date]

## Product Vision
[1 paragraph — what, for whom, why. Based on user's description]

## User Personas
| Persona | Description | Primary goals |
|---------|-------------|---------------|
| ... | ... | ... |

## Feature Priority
| Priority | Feature | Why |
|----------|---------|-----|
| P0 | [core] | ... |
| P1 | [important] | ... |

## Non-Functional Requirements
- [Performance: platform-appropriate targets]
- [Security: platform-appropriate requirements]
- [Accessibility: if applicable]

## Out of Scope (v1)
- [explicit list]
```

Ask user clarifying questions if needed. Present draft and wait for approval before continuing.

---

## Phase 4 — Generate Cursor Rules (.mdc files)

Cursor rules live in `.cursor/rules/` as `.mdc` files. They replace what CLAUDE.md does in Claude Code.

Generate **2-3 rule files** (not one monolith):

### 4a — project-conventions.mdc (alwaysApply: true)
**Purpose**: Core project conventions that apply to ALL code changes.

```yaml
---
description: "Core project conventions, architecture invariants, and workflow rules for [Project Name]"
alwaysApply: true
---
```

Content (~150-200 lines, adapted from user's answers):

1. **Project Overview** — 2-3 sentences (from PRD)
2. **Architecture Pattern** — the chosen architecture with layer diagram
3. **Architecture Invariants** — 8-12 non-negotiable rules. Platform-specific examples:

   **Mobile (iOS/Android/Flutter)**:
   - Entry point and navigation ownership
   - ViewModel pattern specifics
   - Layer rules: Presentation → Domain → Data
   - DI approach and where it's wired
   - State management rules
   - Async pattern
   - Module boundary rules

   **Frontend (React/Vue/Angular/Svelte)**:
   - Component hierarchy and routing
   - State management rules (global vs local)
   - API layer rules
   - Styling rules; no business logic in components

   **Backend (Node/Python/Go/Java/Rust/etc.)**:
   - Layer rules: Controller/Handler → Service → Repository
   - DI/IoC approach
   - Database access rules
   - Error handling and propagation
   - Auth/authz rules

   **PHP (Laravel)**:
   - Controller → Service → Repository; no Eloquent in controllers
   - Form Requests for validation; queue jobs for >200ms work

   **Elixir (Phoenix)**:
   - Context = bounded domain; no cross-context direct calls
   - No business logic in controllers/LiveView callbacks

   **Go**:
   - Explicit interfaces; errors returned not panicked; context first arg

   **Rust**:
   - Trait-based abstractions; no `unwrap()` in production; error types per domain

   **Scala**:
   - Single effect type; no `throw`; repository returns `F[A]`

   **C/C++**:
   - RAII; header/source separation; no global mutable state

   **Zig**:
   - Explicit allocators; error unions; no hidden control flow

4. **Build & Verification**
   ```
   Build: [exact command]
   Lint: [exact command]
   Test: [exact command]
   Run: [exact command]
   ```

5. **Git Conventions** — what to commit, what to ignore (platform-specific)

6. **Skill Reference** — table mapping needs to skills:
   ```
   | Need | Skill |
   |------|-------|
   | New feature | @new-feature |
   | Architecture check | @architecture-guard |
   | Debug a crash/bug | @debugger |
   | Create a new module | @module-creation |
   | Write tests | @test-writing |
   | Build/verify | @[tool]-verification |
   | Before PR | @pr-checklist |
   | Work on ticket | @linear-do / @jira-do |
   ```

**Use Context7** to verify conventions match current framework best practices.

### 4b — [language]-patterns.mdc (alwaysApply: false, with globs)
**Purpose**: Language-specific coding patterns triggered when editing source files.

```yaml
---
description: "[Language] coding patterns and conventions for [Project Name]"
alwaysApply: false
globs: ["**/*.[ext]"]
---
```

Content:
- Naming conventions (types, functions, variables, files)
- File organization within a module/feature
- Pattern templates (ViewModel, Repository, Component, Service, etc.) with actual code shapes
- Async/concurrency idioms
- Error handling patterns
- Forbidden patterns (10-15 anti-patterns with what to use instead)

### 4c — test-patterns.mdc (alwaysApply: false, with globs for test files)
**Purpose**: Testing patterns triggered when editing test files.

```yaml
---
description: "Testing conventions and patterns for [Project Name]"
alwaysApply: false
globs: ["**/*test*.[ext]", "**/*spec*.[ext]", "**/test/**/*.[ext]", "**/__tests__/**/*.[ext]"]
---
```

Content:
- Test naming convention for their framework
- Test structure (Given/When/Then with actual syntax)
- Mock/stub approach
- What to test vs. what NOT to test
- Coverage requirements

**Rules for generating rules:**
- Every invariant must be specific and enforceable
- Use the user's actual framework/tool names
- No placeholder text — if unknown, ask or omit
- `alwaysApply: true` only for project-conventions (always-on context)
- Use `globs` for language/test-specific rules to reduce noise

---

## Phase 5 — Generate Skills

Create each skill in `.cursor/skills/<name>/<name>.md` with frontmatter.

**Use Context7** for each skill to look up current best practices and idioms for the user's language/framework.

### 5a — architecture-guard (`.cursor/skills/architecture-guard/architecture-guard.md`)
```yaml
---
name: architecture-guard
description: >
  Run this skill before any structural change — new module, new service, new interface boundary,
  DI changes, or layer changes. Invoke with @architecture-guard.
---
```
Sections:
- **Layer map** — specific to their architecture (draw the dependency diagram in Mermaid)
- **Architecture checks** — 8-12 items specific to their stack (each a yes/no gate)
- **Dependency decision table** — maps common needs to the correct pattern + anti-pattern
- **Hard stop list** — changes that require team discussion before proceeding
- **Output**: Produce a Mermaid diagram showing where the proposed change fits architecturally

### 5b — debugger (`.cursor/skills/debugger/debugger.md`)
```yaml
---
name: debugger
description: >
  Structured diagnosis protocol for crashes, bugs, and unexpected behavior.
  Invoke with @debugger when something breaks.
---
```
Sections:
- **Diagnosis protocol**: Reproduce → Capture logs → Classify (crash/logic/UI/network) → Locate layer → Root cause → Fix → Verify
- **Log capture**: platform-specific (Xcode console / logcat / browser devtools / server logs)
- **Crash/error classification**: 8-10 common patterns with log signatures and usual causes (table format)
- **Deep-dive sections**: 2-3 platform-specific common silent bugs (e.g., Combine subscription not firing for iOS, unhandled promise rejection for Node, nil pointer for Go)
- **What NOT to do**: 4-5 anti-patterns (don't add console.log and leave it, don't disable SSL, don't catch-and-silence)

### 5c — module-creation (`.cursor/skills/module-creation/module-creation.md`) — only if modular architecture
```yaml
---
name: module-creation
description: >
  Step-by-step guide for creating a new module, package, or feature directory.
  Invoke with @module-creation.
---
```
Sections:
- **Before you start**: Spec required (if not from @new-feature, ask for one)
- **Step 0**: Decide module type (decision table specific to their module system)
- **Step 1**: Design before scaffolding — produce HLD, LLD, data flow diagrams (Mermaid). STOP and confirm.
- **Scaffold steps**: exact commands for their package system (swift package init, npm init, etc.)
- **Required files in order**: interfaces/types first → implementations → DI wiring → tests
- **Common mistakes**: 5-8 items specific to their stack

### 5d — test-writing (`.cursor/skills/test-writing/test-writing.md`)
```yaml
---
name: test-writing
description: >
  Test writing guide — what to test, how to structure tests, mock patterns.
  Invoke with @test-writing.
---
```
Sections:
- **Pragmatic coverage rule**: table mapping what was changed to minimum test requirement
- **Test naming convention**: for their test framework
- **Test structure**: Given/When/Then with actual framework syntax (full code template)
- **Mock/stub templates**: 1-2 concrete mock examples in their language using their mock library
- **Fixture/factory patterns**: how to create test data
- **Coverage requirements**: domain/data ≥80%, no file drops >2%
- **What NOT to test**: framework internals, trivial getters, UI layout

### 5e — [tool]-verification (`.cursor/skills/[tool]-verification/[tool]-verification.md`)
```yaml
---
name: [tool]-verification
description: >
  Build, test, and verification protocol. Invoke with @[tool]-verification.
---
```
Sections:
- **Project build info**: table with workspace/project, scheme/target, simulator/device/server, config
- **Build verification levels**: table mapping change type to verification command
- **Definition of done**: 5-point checklist (lint, format, build, test, screenshot/verify)
- **Running a build**: exact commands
- **Common build failures**: table with error → cause → fix
- **Running tests**: exact commands, module filtering
- **Screenshots/UI verification**: if applicable
- **The feedback loop**: Write → lint → build → test → verify → done

### 5f — pr-checklist (customize existing `.cursor/skills/pr-checklist/pr-checklist.md`)
Read existing and adapt:
- Add platform-specific checks (accessibility, security, performance)
- Reference correct skills and verification commands
- 7 sections: Architecture, Code Quality, Tests, Security, Performance, Build/Lint, PR Description

### 5g — prd-spec (customize existing `.cursor/skills/prd-spec/prd-spec.md`)
Read existing and adapt:
- Replace generic references with platform-specific patterns
- Replace PM tool references
- Keep lightweight spec format and enrichment process

### 5h — code-review (`.cursor/skills/code-review/code-review.md`)
```yaml
---
name: code-review
description: >
  Code review checklist — run this to review code changes before PR.
  Invoke with @code-review.
---
```
Sections:
- **Review dimensions**: Correctness, Architecture, Tests, Code Quality, Security, Performance
- **Severity levels**: Blocker / Major / Minor / Nit (with definitions)
- **Feedback format**: `[Severity] — file:line — issue — suggested fix`
- **Approval criteria**: zero blockers, zero majors, build passes

### 5i — ci-fixer (`.cursor/skills/ci-fixer/ci-fixer.md`)
```yaml
---
name: ci-fixer
description: >
  Diagnose and fix build/CI failures autonomously. Invoke with @ci-fixer when build breaks.
---
```
Sections:
- **Diagnostic approach**: Read FULL error → classify → reproduce locally → fix root cause (not symptom)
- **Common fixes**: 8-10 platform-specific patterns with diagnosis and fix
- **Lessons protocol**: After every fix, add to `tasks/lessons.md`
- **Escalation**: After 3 attempts, stop and report what was tried
- **Commit format**: `[ci-fix] [<module>] <description>`

### 5j — refactor (`.cursor/skills/refactor/refactor.md`)
```yaml
---
name: refactor
description: >
  Safe refactoring guide — improves code quality without changing behavior.
  Invoke with @refactor after code review approval.
---
```
Sections:
- **Cardinal rule**: Never refactor + change behavior in same commit
- **Scope IN**: Reduce complexity, extract duplication, improve names, language-idiomatic patterns
- **Scope OUT**: Change public API, change behavior, add features, modify tests
- **Safe refactoring sequence**: Understand → test first → refactor → verify → confirm
- **Elegance test**: "Would I write this from scratch knowing what I know now?"

### 5k — [language]-researcher (`.cursor/skills/[language]-researcher/[language]-researcher.md`)
```yaml
---
name: [language]-researcher
description: >
  Research agent for [platform] topics. Returns structured summaries, never writes production code.
  Invoke with @[language]-researcher.
---
```
Sections:
- **Research protocol**: Clarify question → search docs (use Context7) → cross-reference project constraints → structured output
- **Output format**: API/Pattern | Available Since | Compatible | Summary | Caveats | Recommended Approach | Sources
- **Project constraints**: Min version, framework preferences, library restrictions

### 5l — old-app-researcher — ONLY if user is rebuilding from legacy
```yaml
---
name: old-app-researcher
description: >
  Reads legacy codebase at [path]. Extracts behavioral contracts, anti-patterns. Never writes code.
  Invoke with @old-app-researcher.
---
```
Sections:
- **Path check**: Verify legacy repo exists at configured path
- **Signal classification**: CARRY FORWARD / ANTI-PATTERN / CONTEXT ONLY
- **Output format**: Question | Files read | Findings (classified) | Anti-patterns | Recommendations

### 5m — linear-do / jira-do (`.cursor/skills/linear-do/linear-do.md`) — only if user has PM tool

```yaml
---
name: linear-do
description: >
  Work on an existing Linear ticket. Provide the ticket ID and this skill fetches context,
  classifies the work, and routes to the right workflow. Invoke with @linear-do TICKET-ID.
---
```
Sections:
- **Step 1 — Fetch**: Use Linear/Jira MCP to get ticket details + subtasks. Mark In Progress.
- **Step 2 — Classify**: Feature → Route A | Bug → diagnose/fix | Simple task → Route B
- **Step 3 — Execute**:
  - **Feature (Route A)**:
    1. Check `docs/specs/` for existing spec → if not found, build from ticket via @prd-spec
    2. Run @architecture-guard
    3. Design and plan (A3 from @new-feature)
    4. On approval: create subtasks in PM tool linked to this ticket as parent, with `blockedBy` dependencies and priority inherited from parent ticket
    5. Implement layer by layer, update subtask statuses at each milestone
    6. Full verification + @pr-checklist
    7. Mark parent ticket `In Review` when PR is open
  - **Bug**: Reproduce → diagnose → fix → verify → update ticket with root cause → mark Done
  - **Simple task (Route B)**: Implement → verify → commit → mark Done
- **PM status transitions table**: same as @new-feature (Backlog → In Progress → Done/Blocked/Cancelled)

---

## Phase 6 — Generate the New Feature Skill (Master Orchestrator)

This is the most important skill — it orchestrates the entire agentic loop.

Create `.cursor/skills/new-feature/new-feature.md`:

```yaml
---
name: new-feature
description: >
  Entry point for any new feature. Collects a spec, classifies complexity, and routes to the
  right workflow — either direct implementation or full plan-first development.
  Invoke with @new-feature [description].
---
```

**Structure must include:**

### Step 0 — Get the Spec
If not provided in structured format, ask for:
```
## [Feature Name]
### Goal
### Constraints
### What done looks like
### What I'm NOT specifying
```

### Step 1 — Classify
- **Route A** (full feature): New screen/module/service, 3+ files, new API endpoint, complex state, new data model
- **Route B** (simple task): ≤2 files, no new module/interface, obvious path, <30 min
- When in doubt → Route A

### Route B — Direct Implementation
1. Read relevant files
2. Implement
3. Verify: build → test → lint
4. Done

### Route A — Full Feature
- **A1**: Ask clarifying questions (only blocking ones)
- **A2**: Architecture check — run @architecture-guard checks, verify the change fits
- **A3**: Design and plan
  - A3.1 HLD (Mermaid component diagram)
  - A3.2 LLD (Mermaid class/interface diagram)
  - A3.3 Data flow (Mermaid sequence diagram)
  - A3.4 Multiple approaches (only if rules don't determine the answer — present options, wait for user choice)
  - A3.5 Implementation plan (files to create/modify, implementation order, verification at each step)
  - **STOP — wait for user approval**
- **A4**: Create PM issues (if Linear/Jira configured):
  - Create epic: title `[Epic] <feature>`, description = plan summary + acceptance criteria, state = Backlog, priority (1=Urgent→4=Low), assignee if known
  - Create subtasks: one per implementation step, linked via `parentId`, inherit priority
  - Set `blockedBy` dependencies: interface tasks block impl tasks → impl blocks tests → tests block review
  - Record all issue IDs in `tasks/<feature-name>.md`
  - If no PM tool: skip, track only in tasks/ files
- **A5**: Implement layer by layer (platform-specific order):
  - Mobile: Interfaces → Models → Repository → ViewModel → View → DI → Tests
  - Frontend: Types → API layer → State/Store → Components → Routing → Tests
  - Backend: Interfaces → Models → Repository → Service → Controller → DI → Tests
  - **Build check after each layer** using @[tool]-verification
  - **Update PM subtask**: `In Progress` when starting a layer, `Done` when verified
- **A6**: Full verification
  - [ ] Lint clean
  - [ ] Build passes
  - [ ] All tests pass
  - [ ] UI verified (screenshot/browser/emulator if applicable)
  - [ ] Code review: run @code-review
  - [ ] Update PM epic to `In Review`
- **A7**: Run @pr-checklist

### Quick Reference table
Map needs to the deeper skill: @architecture-guard, @module-creation, @test-writing, @[tool]-verification, @debugger, @pr-checklist, @[language]-conventions (from rules)

---

## Phase 7 — Utility Skills (generate if relevant)

Create simple skills for common operations:

**build** (`.cursor/skills/build/build.md`): "Build the project. Run: `[exact command]`. Report result."

**test** (`.cursor/skills/test/test.md`): "Run tests. Run: `[exact command]`. If specific module requested, filter."

**lint** (`.cursor/skills/lint/lint.md`): "Run linter. Run: `[exact command]`. Auto-fix where possible."

**fix-build** (`.cursor/skills/fix-build/fix-build.md`): "Diagnose build failure. Run @ci-fixer with current error output."

---

## Phase 8 — README & Verification

### 8a — Generate README.md
Write a project README that includes:
- What the project is (from PRD)
- Getting started — prerequisites, setup, build/run
- Cursor setup — explain the skill-driven workflow:
  - `@new-feature` — start any new feature
  - `@linear-do` / `@jira-do` — work on a ticket (if applicable)
  - `@build`, `@test`, `@lint` — utility skills
  - How skills chain: new-feature → architecture-guard → implementation → test-writing → code-review → pr-checklist
- Project structure with descriptions
- Architecture overview (point to project-conventions.mdc for details)

### 8b — Verify all generated files
Review every file and confirm:
- [ ] project-conventions.mdc is ~150-200 lines, concise, zero placeholder text
- [ ] All skills reference the correct language, framework, and tools
- [ ] All skills reference each other correctly (via @skill-name)
- [ ] All rules use correct `globs` patterns for the language
- [ ] docs/PRD.md is filled in with real content
- [ ] README accurately describes the setup
- [ ] Cross-references between files are consistent
- [ ] `.gitignore` covers the project's artifacts

### 8c — Present summary
```
Setup complete! Here's what was generated:

Rules (.cursor/rules/):
  - project-conventions.mdc (alwaysApply: true) — architecture invariants
  - [language]-patterns.mdc — coding patterns (triggered on source files)
  - test-patterns.mdc — testing patterns (triggered on test files)

Skills (.cursor/skills/):
  - @new-feature — start any new feature (master orchestrator)
  - @architecture-guard — pre-structural-change verification
  - @debugger — crash/bug diagnosis protocol
  - @module-creation — new module scaffolding (if applicable)
  - @test-writing — test conventions and patterns
  - @[tool]-verification — build/test/lint protocol
  - @code-review — code review checklist
  - @ci-fixer — build failure diagnosis
  - @refactor — safe refactoring guide
  - @[language]-researcher — platform research
  - @pr-checklist — pre-PR verification
  - @prd-spec — spec writing and enrichment
  - @linear-do / @jira-do — ticket workflow (if applicable)
  - @old-app-researcher — legacy codebase research (if applicable)
  - @build, @test, @lint — utility skills

docs/PRD.md — product requirements
README.md — project documentation

To start building: @new-feature [description]
To work on a ticket: @linear-do TICKET-ID
```

---

## Rules for the Entire Setup

1. **Never generate placeholder text** — if you don't know something, ask or omit
2. **Use Context7** for every skill that references language/framework specifics
3. **Ask before overwriting** — if a file already exists with custom content, show the diff and confirm
4. **One phase at a time** — complete each phase before moving to the next
5. **Verify at the end** — don't skip Phase 8b
6. **Adapt the questions** — these are guidelines, not a rigid script. Skip irrelevant questions, ask missing ones.
7. **Keep rules concise** — push detailed guides into skills, not into .mdc rules
8. **Every skill must be self-contained** — reading one skill should give enough context to execute its purpose (though it may reference other skills for handoff)
9. **Cursor-specific formatting**:
   - Rules: `.cursor/rules/<name>.mdc` with `description`, `alwaysApply`, optional `globs`
   - Skills: `.cursor/skills/<name>/<name>.md` with `name` and `description` frontmatter
   - Cross-references use `@skill-name` syntax
   - MCP config goes in `.cursor/mcp.json`
