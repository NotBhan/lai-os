# Code Standards

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the engineering standards, coding conventions, and development practices for LAIOS.

Every contributor and AI agent must follow these standards to ensure consistency, maintainability, and long-term scalability.

---

# Engineering Principles

Development within LAIOS follows these core principles:

* Simplicity over complexity.
* Readability over cleverness.
* Explicit behavior over implicit behavior.
* Composition over inheritance.
* Modular design over monolithic implementations.
* Documentation before implementation.
* Maintainability over premature optimization.

Every change should improve or preserve code quality.

---

# Repository Structure

The repository follows a **feature-first architecture**.

Each feature owns its own implementation.

Example:

```text
src/
├── agents/
├── workspace/
├── models/
├── tools/
├── terminal/
├── permissions/
├── storage/
├── chat/
├── logging/
└── ...
```

Avoid organizing code by file type.

Prefer feature ownership.

---

# Technology Stack

| Component    | Standard     |
| ------------ | ------------ |
| Desktop      | Tauri 2      |
| Backend      | Rust         |
| Frontend     | React        |
| Language     | TypeScript   |
| Styling      | Tailwind CSS |
| Components   | shadcn/ui    |
| Database     | SQLite       |
| Local Models | Ollama       |

Do not introduce alternative frameworks without architectural justification.

---

# Rust Standards

## General

* Follow official Rust formatting (`rustfmt`).
* Keep modules focused.
* Avoid unnecessary `unsafe`.
* Prefer enums over boolean flags.
* Prefer `Result` over panics.
* Use ownership correctly instead of excessive cloning.

---

## File Organization

Each Rust module should have a single responsibility.

Avoid files larger than approximately 500 lines unless justified.

---

## Naming

Types:

```rust
WorkspaceManager
AgentRuntime
ModelProvider
```

Functions:

```rust
create_workspace()
load_configuration()
execute_tool()
```

Constants:

```rust
DEFAULT_TIMEOUT
MAX_CONTEXT_SIZE
```

Modules:

```text
workspace
permissions
terminal
```

---

# TypeScript Standards

Use strict mode.

Prefer:

* interfaces for contracts
* readonly where appropriate
* explicit return types for public functions

Avoid:

* `any`
* deeply nested components
* unnecessary abstractions

---

# React Standards

Prefer:

* Functional components
* Hooks
* Composition
* Small reusable components

Avoid:

* Class components
* Business logic inside UI components
* Excessive prop drilling

---

# Component Organization

Each UI component should own:

```text
Component/
├── Component.tsx
├── styles.ts
├── types.ts
└── index.ts
```

When complexity increases, split responsibilities instead of creating very large files.

---

# Naming Conventions

Directories:

```text
workspace
permissions
logging
```

Files:

```text
workspace-manager.ts
permission-service.rs
terminal-runtime.rs
```

React Components:

```text
WorkspaceView.tsx
AgentPanel.tsx
TerminalView.tsx
```

Interfaces:

```text
Workspace
Agent
PermissionRequest
```

Enums:

```text
AgentStatus
WorkspaceState
PermissionMode
```

---

# Error Handling

Never silently ignore errors.

Every error should:

* be logged
* contain meaningful context
* be recoverable where possible

Avoid generic messages such as:

```text
Something went wrong.
```

Prefer:

```text
Unable to start terminal session.

Reason:
Permission denied.
```

---

# Logging

Every major subsystem should emit structured logs.

Log categories include:

* System
* Workspace
* Agent
* Tool
* Model
* Terminal
* Database

Logs should contain sufficient context for debugging while avoiding sensitive information.

---

# Testing Standards

Every feature should include appropriate tests.

Testing priorities:

1. Unit Tests
2. Integration Tests
3. End-to-End Tests

Critical business logic must be tested before merging.

---

# Documentation Standards

Every public module should include documentation describing:

* Purpose
* Responsibilities
* Public interfaces
* Limitations

Major architectural changes must update:

* Architecture Context
* Progress Tracker
* Relevant AGENTS.md files

Documentation is considered part of the implementation.

---

# Git Standards

Commit messages should follow:

```text
feat: add workspace manager

fix: resolve terminal startup issue

refactor: simplify permission service

docs: update architecture context

test: add workspace integration tests
```

Small, focused commits are preferred.

Avoid unrelated changes in a single commit.

---

# Dependencies

Before introducing a dependency:

* Verify active maintenance.
* Prefer stable libraries.
* Minimize dependency count.
* Document the reason for adoption.

Avoid duplicate libraries serving the same purpose.

---

# Performance Guidelines

Optimize only after correctness.

Priorities:

1. Correctness
2. Readability
3. Maintainability
4. Performance

Measure before optimizing.

---

# Security Standards

Never:

* hardcode credentials
* bypass permission checks
* expose secrets in logs
* execute privileged actions without validation

Security reviews are required for runtime, permissions, storage, and tool execution changes.

---

# Definition of Done

A feature is considered complete when:

* Requirements are implemented.
* Code follows project standards.
* Tests pass.
* Documentation is updated.
* Relevant AGENTS.md files are updated if necessary.
* No critical warnings remain.
* The feature integrates cleanly with existing modules.

---

# Code Review Checklist

Before merging, verify:

* Single responsibility maintained.
* No unnecessary complexity introduced.
* Consistent naming.
* Proper error handling.
* Tests included.
* Documentation updated.
* No unrelated code modified.
* Architecture remains consistent.

---

# Guiding Principle

Every line of code should contribute to a maintainable, modular, and extensible desktop application. Code written today should remain understandable and adaptable months or years into the project's evolution.
