---
name: architecture-guard
description: >
  Run this skill before any structural change — new module, new service, new interface boundary,
  DI changes, or layer changes. Produces an architectural impact assessment with Mermaid diagram.
  Invoke with @architecture-guard.
---

# Architecture Guard

Run this check before writing any structural code. A structural change is: new module, new service,
new interface/protocol, DI wiring change, layer boundary change, or new external dependency.

---

## Layer Map

> **This section is customized by @cursor-setup for your project.**
> Replace with your project's actual layer hierarchy.

```
Presentation Layer (UI, API controllers, CLI handlers)
  └── Domain Layer (use cases, business logic, domain models)
        └── Data Layer (repositories, data sources, external integrations)
              └── Core / Shared (interfaces, utilities, shared types)
```

**Dependency rule:** outer layers depend on inner layers via interfaces only. Never the reverse.

---

## Architecture Checks

Before proceeding with a structural change, verify each item:

```
[ ] 1. Layer boundaries — no outer layer importing inner layer directly
[ ] 2. All new dependencies injected via interfaces — no concrete types in constructors
[ ] 3. DI/composition root is the only place concrete types are instantiated
[ ] 4. No circular dependencies introduced
[ ] 5. Module structure follows established conventions
[ ] 6. No service locator pattern inside feature modules
[ ] 7. No business logic in the presentation layer
[ ] 8. State management follows the project's standard pattern
```

If ANY check fails → fix before proceeding. Do not proceed with violations.

---

## Dependency Decision Table

| I need to... | Correct pattern | Anti-pattern |
|---|---|---|
| Access a service from a feature | Inject the interface via constructor | Import the concrete implementation |
| Share types between features | Put in Shared/Core module | Import one feature from another |
| Add a new external dependency | Add to package manifest, inject via interface | Direct import in feature code |
| Access the database | Repository interface in domain, impl in data | Direct DB calls in service/ViewModel |

---

## Hard Stop List

These changes require team discussion BEFORE implementation:
- Changes to the main entry point / app bootstrap
- Changes to the DI container configuration
- Adding a new external dependency
- Changing a shared interface used by 2+ modules
- Changes to auth/security infrastructure
- Database schema changes

If your change touches any of the above → STOP. Notify the user and explain the impact.

---

## Output: Architectural Impact Diagram

After running the checks, produce a Mermaid diagram showing:
1. Where the proposed change fits in the layer map
2. Which modules are affected
3. Which interfaces are touched
4. Direction of dependencies

```mermaid
graph TD
    subgraph "Affected Area"
        NewComponent["New Component"]
        ExistingModule["Existing Module"]
    end
    NewComponent -->|"via interface"| ExistingModule
```

Present the diagram and checks to the user before implementation begins.

---

## Handoff

- **Called from**: @new-feature (Step A2) — automatically before any Route A structural change
- **Called from**: @module-creation — before scaffolding any new module
- **Returns to**: @new-feature A3 (Design) if all checks pass
- **Stops at**: Hard Stop List items — notify user, do not proceed to A3
