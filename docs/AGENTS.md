# Purpose

Owns the project's durable documentation.

This directory contains the canonical documentation describing the vision, architecture, engineering standards, workflows, UI, progress, and system design of LAIOS.

Documentation within this directory is considered the authoritative source of truth for the project.

---

# Ownership

Owns:

- Project Overview
- Architecture Context
- Code Standards
- AI Workflow Rules
- UI Context
- Progress Tracker
- Design Specifications

Does not own:

- Source code
- Tests
- Build scripts
- Runtime configuration

---

# Local Contracts

- Documentation is the authoritative reference for implementation.
- Documentation must remain synchronized with implementation.
- Design documents describe intended behavior before implementation.
- Prefer updating existing documents over creating new ones.
- Remove obsolete or contradictory information immediately.
- Avoid documenting temporary implementation details unless they become durable project contracts.

---

# Work Guidance

- Keep documentation concise, structured, and implementation-focused.
- Maintain consistency across all documents.
- Use one document per major responsibility.
- Preserve stable architectural decisions.
- Document rationale when introducing significant architectural changes.
- Update documentation before or alongside implementation.

---

# Verification

- Documentation reflects the current implementation.
- Architecture documentation remains internally consistent.
- No duplicated or conflicting project guidance exists.
- Every design document aligns with the project architecture.

---

# Child DOX Index

docs/
├── design/
│ └── AGENTS.md
│
├── project-overview.md
├── architecture-context.md
├── code-standards.md
├── ai-workflow-rules.md
├── ui-context.md
└── progress-tracker.md

---