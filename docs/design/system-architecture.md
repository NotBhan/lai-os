# System Architecture

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the runtime architecture of LAIOS.

It explains how the major subsystems interact, the boundaries between them, and the flow of data through the application.

This document serves as the implementation blueprint for the desktop application.

---

# Architectural Philosophy

LAIOS follows a layered architecture.

Each subsystem has a single responsibility and communicates only through well-defined interfaces.

Goals:

* Loose coupling
* High cohesion
* Testability
* Extensibility
* Predictable execution

Business logic must remain independent of the user interface.

---

# High-Level Architecture

```text
┌─────────────────────────────────────────────┐
│                 Desktop UI                  │
│        React + TypeScript + Tauri           │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│              Application Core               │
│                                             │
│ Workspace │ Agents │ Models │ Chat │ Logs   │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│              Runtime Services               │
│                                             │
│ Tool Runtime │ Model Runtime │ Permissions  │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│                 Infrastructure              │
│                                             │
│ SQLite │ Filesystem │ Terminal │ Ollama     │
└─────────────────────────────────────────────┘
```

---

# Core Subsystems

The MVP consists of the following subsystems:

* App
* Workspace
* Agent Runtime
* Chat
* Model Runtime
* Tool Runtime
* Permission Manager
* Storage
* Logging
* Configuration

Each subsystem owns its own responsibilities.

---

# Workspace-Centric Design

Every operation occurs inside a Workspace.

```text
Workspace
│
├── Chat
├── Agents
├── Models
├── Logs
├── Settings
└── Storage
```

Nothing should exist outside a workspace except global application settings.

---

# Request Flow

Every user request follows the same lifecycle.

```text
User
    │
    ▼
Desktop UI
    │
    ▼
Application Core
    │
    ▼
Agent Runtime
    │
    ▼
Model Runtime
    │
    ▼
Tool Runtime (optional)
    │
    ▼
Permission Manager
    │
    ▼
Operating System
```

---

# Runtime Communication

Subsystems communicate only through public interfaces.

```text
Workspace
     │
     ▼
Agent Runtime
     │
     ├────────► Model Runtime
     │
     └────────► Tool Runtime
                     │
                     ▼
             Permission Manager
```

Direct cross-module dependencies should be avoided.

---

# Storage Architecture

Persistent data:

* SQLite
* Workspace metadata
* Logs
* Configuration

Transient data:

* Active conversations
* Running agents
* Tool execution state
* Streaming responses

Runtime state should be reconstructable after restart whenever practical.

---

# Event Flow

The application follows an event-driven model.

Examples:

```text
Workspace Opened

↓

Load Database

↓

Load Agents

↓

Initialize Models

↓

Ready
```

Another example:

```text
User Prompt

↓

Agent Runtime

↓

Model Runtime

↓

Response Stream

↓

UI Update
```

---

# Threading Model

The MVP should separate:

* UI thread
* Agent execution
* Model inference
* Tool execution

Long-running tasks must not block the user interface.

---

# Failure Isolation

Subsystem failures should remain isolated.

Examples:

* Model crash should not close the application.
* Tool failure should not terminate an agent.
* Agent failure should not corrupt the workspace.
* Workspace failure should not affect other workspaces.

---

# Security Boundaries

The architecture defines three primary security boundaries.

1. UI ↔ Core
2. Agent ↔ Tool Runtime
3. Tool Runtime ↔ Operating System

Every privileged operation must cross the Permission Manager.

---

# Future Evolution

The architecture is intentionally designed to accommodate:

* Plugin Runtime
* Memory System
* Task Scheduler
* Model Router
* Git Runtime
* Embedded Editor
* MCP Integration
* Remote Agents

These modules should integrate through existing interfaces rather than requiring architectural redesign.

---

# Architectural Principles

Every subsystem should satisfy the following principles:

* Single responsibility
* Explicit interfaces
* Workspace isolation
* Permission-based execution
* Event-driven communication
* Local-first operation
* Extensible design

These principles define the implementation contract for all future development of LAIOS.
