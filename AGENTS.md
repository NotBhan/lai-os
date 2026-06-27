# DOX Framework

* DOX is the authoritative `AGENTS.md` hierarchy for this repository.
* Every AI agent and contributor must follow the applicable DOX chain before making changes.
* All repository work must remain consistent with the current documentation, architecture, and project standards.

---

# Core Contract

* `AGENTS.md` files are binding work contracts for their respective subtrees.
* Every file, directory, document, asset, and implementation must remain understandable using the nearest applicable `AGENTS.md` together with every parent `AGENTS.md` above it.
* Child `AGENTS.md` files extend the parent contract and may introduce additional local requirements but must never weaken or contradict parent-level DOX rules.

---

# Read Before Editing

Before making any change:

## 1. Read the Repository DOX

Read the repository root `AGENTS.md`.

---

## 2. Read the Core Project Documentation

Read the project documentation in the following order:

1. `docs/project-overview.md`
2. `docs/architecture-context.md`
3. `docs/code-standards.md`
4. `docs/ai-workflow-rules.md`
5. `docs/progress-tracker.md`
6. `docs/ui-context.md` *(only when UI work is involved)*

These documents define the global architecture, engineering standards, workflows, and project goals.

---

## 3. Read the Applicable DOX Chain

1. Identify every file or directory that will be modified.
2. Walk from the repository root to each target path.
3. Read every `AGENTS.md` encountered along each route.
4. Continue into child `AGENTS.md` files whenever their scope includes the target.
5. Use the nearest `AGENTS.md` as the local work contract while inheriting every applicable parent contract.

Never rely on memory.

Always re-read the applicable documentation and DOX chain during the current session before making changes.

---

# Update After Editing

Every meaningful implementation requires a DOX review before the task is complete.

Update the nearest owning `AGENTS.md` whenever changes affect:

* purpose
* ownership
* responsibilities
* workflow
* contracts
* directory structure
* interfaces
* permissions
* constraints
* durable project behavior

Update parent documents whenever repository structure or ownership changes.

Update child documents whenever parent changes modify local expectations.

Remove outdated or contradictory documentation immediately.

Minor implementation details that do not alter contracts may not require documentation updates, but the DOX review must still occur.

---

# Hierarchy

The repository uses hierarchical documentation.

```
Root AGENTS.md
        │
        ├── docs/
        │       ├── AGENTS.md
        │       │
        │       └── design/
        │               └── AGENTS.md
        │
        ├── src/
        │       └── AGENTS.md
        │
        ├── scripts/
        │       └── AGENTS.md
        │
        └── tests/
                └── AGENTS.md
```

Parent documents define repository-wide rules.

Child documents define domain-specific implementation guidance.

The closer the documentation is to the implementation, the more specific it should become.

---

# Child Document Shape

Create a child `AGENTS.md` whenever a directory becomes a durable architectural boundary.

Each child document should follow this structure:

* Purpose
* Ownership
* Local Contracts
* Work Guidance
* Verification
* Child DOX Index

Leave sections empty if no stable guidance currently exists.

Avoid speculative documentation.

---

# Style

DOX documents should remain:

* concise
* operational
* current
* implementation-oriented

Document stable contracts rather than temporary development notes.

Avoid duplicating repository-wide rules inside multiple child documents.

Delete obsolete guidance instead of preserving historical notes.

---

# Closeout

Before considering work complete:

1. Re-check the DOX chain for every modified path.
2. Update the nearest owning `AGENTS.md` where required.
3. Update affected parent or child documents when responsibilities change.
4. Refresh every affected Child DOX Index.
5. Remove obsolete documentation.
6. Execute any existing verification steps.
7. Report which `AGENTS.md` files were updated and explain why any applicable documents were intentionally left unchanged.

---

# User Preferences

Repository-wide preferences:

* LAIOS is a desktop-first application.
* The project follows a local-first philosophy.
* The repository follows a feature-first architecture.
* Documentation should be completed before implementation whenever practical.
* Major architectural decisions should be reflected in the documentation before implementation.
* Prefer modular, maintainable, and explicit designs over unnecessary abstraction.

Feature-specific preferences should be documented in the nearest applicable child `AGENTS.md`.

---

# Child DOX Index

```
/
├── docs/
│   ├── AGENTS.md
│   │
│   └── design/
│       └── AGENTS.md
│
├── src/
│   └── AGENTS.md
│
├── scripts/
│   └── AGENTS.md
│
└── tests/
    └── AGENTS.md
```

This index must be updated whenever the repository hierarchy changes.
