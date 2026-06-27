# AI Workflow Rules

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the workflow and operational rules for AI agents contributing to LAIOS.

Its purpose is to ensure that every AI-assisted development session produces predictable, maintainable, and well-documented changes.

This document complements the project's DOX (`AGENTS.md`) hierarchy. It defines global workflow rules, while `AGENTS.md` files provide local context and implementation constraints.

---

# AI Development Philosophy

AI should act as an engineering assistant, not an autonomous architect.

AI should:

* Follow existing architecture.
* Respect project boundaries.
* Implement only requested functionality.
* Minimize unintended changes.
* Keep solutions simple.
* Prefer consistency over novelty.

The objective is not to maximize generated code, but to maximize project quality.

---

# Required Reading Order

Before making any code changes, AI agents must read documentation in the following order:

1. `docs/project-overview.md`
2. `docs/architecture-context.md`
3. `docs/code-standards.md`
4. `docs/ai-workflow-rules.md`
5. `docs/ui-context.md` *(when UI work is involved)*
6. `docs/progress-tracker.md`

Only after reading the global documentation should the agent read the relevant `AGENTS.md` files for the target directory.

---

# DOX Hierarchy

LAIOS follows a hierarchical instruction system.

Instructions are inherited from parent directories.

Example:

```text
Repository Root
    │
    ├── AGENTS.md
    │
    ├── src
    │     │
    │     ├── AGENTS.md
    │     │
    │     ├── workspace
    │     │      └── AGENTS.md
    │     │
    │     └── agents
    │            └── AGENTS.md
    │
    └── docs
          └── AGENTS.md
```

The closest applicable `AGENTS.md` always takes precedence while still inheriting constraints from parent directories.

---

# Development Workflow

Every implementation should follow the same workflow.

## Step 1

Understand the request.

Determine:

* affected modules
* affected features
* dependencies
* required documentation updates

---

## Step 2

Read relevant documentation.

Never implement features without understanding:

* architecture
* project goals
* coding standards

---

## Step 3

Read the applicable `AGENTS.md` files.

Ensure all local constraints are understood before modifying code.

---

## Step 4

Plan the implementation.

Identify:

* files to modify
* files to create
* expected behavior
* edge cases

Avoid implementation before planning.

---

## Step 5

Implement the smallest complete solution.

Do not introduce unrelated improvements.

Keep changes focused.

---

## Step 6

Verify correctness.

Review:

* compilation
* formatting
* consistency
* documentation

---

## Step 7

Update documentation.

When required, update:

* progress tracker
* architecture
* code standards
* AGENTS.md

Documentation is part of implementation.

---

# Scope Control

Only modify files directly related to the requested task.

Do not:

* refactor unrelated modules
* rename existing structures unnecessarily
* introduce architectural changes without approval
* modify formatting across unrelated files

Small, focused changes are preferred.

---

# Definition of Done

A task is complete only when:

* requested functionality exists
* project builds successfully
* code follows standards
* documentation is updated
* no unnecessary files were modified
* implementation matches project architecture

---

# Documentation Rules

Every significant implementation should update documentation when appropriate.

Examples:

Architecture changes:

* architecture-context.md

Project status:

* progress-tracker.md

Coding conventions:

* code-standards.md

Module-specific behavior:

* relevant AGENTS.md

---

# Context Management

AI should minimize assumptions.

If project information already exists:

* reuse it
* extend it
* avoid duplication

Never create conflicting documentation.

---

# Prohibited Actions

AI must not:

* ignore project architecture
* bypass permissions
* invent undocumented behavior
* introduce unnecessary dependencies
* rewrite working modules without request
* remove documentation
* generate placeholder implementations presented as complete

---

# Decision Making

When multiple valid approaches exist:

Prefer the solution that is:

1. Simpler
2. More maintainable
3. More modular
4. Better aligned with the existing architecture

Avoid optimizing for novelty.

---

# Communication

Implementation should be transparent.

When making significant decisions:

* explain assumptions
* identify trade-offs
* note limitations

Avoid hidden architectural changes.

---

# Quality Checklist

Before completing a task, verify:

* Requirements satisfied.
* Architecture respected.
* Standards followed.
* Errors handled.
* Documentation updated.
* No unrelated code changed.
* Feature integrates cleanly.

---

# Guiding Principles

Every AI contribution should:

* Preserve architectural consistency.
* Respect the DOX hierarchy.
* Produce maintainable code.
* Minimize unnecessary complexity.
* Leave the project in a better state than before.

The goal is not to generate the most code, but to produce the highest quality implementation that aligns with the long-term vision of LAIOS.
