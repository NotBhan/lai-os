# Architecture Context

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the architecture of LAIOS and serves as the primary technical reference for development.

It describes the major subsystems, their responsibilities, interactions, and architectural constraints. Every implementation decision should align with the principles defined in this document.

---

# Architecture Philosophy

LAIOS follows a modular, desktop-first architecture.

The application is composed of independent subsystems that communicate through well-defined interfaces rather than direct coupling.

The architecture is designed to be:

* Modular
* Extensible
* Local-first
* Secure
* Testable
* Maintainable

Every subsystem should have a single responsibility.

---

# High-Level Architecture

```
┌──────────────────────────────────────────────┐
│                  Desktop UI                  │
│        (React + TypeScript + Tauri)          │
└──────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│               Application Core               │
│                                              │
│ Workspace │ Agents │ Models │ Permissions    │
│ Chat      │ Tools  │ Logging│ Configuration  │
└──────────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│               Runtime Services               │
│                                              │
│ Ollama │ Terminal │ Filesystem │ SQLite      │
└──────────────────────────────────────────────┘
```

---

# System Layers

LAIOS is organized into three architectural layers.

## Presentation Layer

Responsible for user interaction.

Components include:

* Dashboard
* Sidebar
* Workspace View
* Chat Interface
* Terminal Panel
* Settings
* Notifications

Responsibilities:

* Display data
* Collect user input
* Visualize runtime state

Business logic should not exist within this layer.

---

## Application Layer

Coordinates application behavior.

Responsibilities include:

* Workspace lifecycle
* Agent management
* Tool execution
* Model communication
* Permission validation
* Configuration management
* Logging

This layer contains the majority of the application's business logic.

---

## Runtime Layer

Provides access to operating system resources.

Responsibilities include:

* Launching language models
* Filesystem access
* Terminal sessions
* SQLite persistence
* External process execution

This layer interacts directly with the host operating system.

---

# Core Modules

## App

Coordinates application startup and shutdown.

Responsibilities:

* Initialize services
* Load configuration
* Restore previous session
* Handle application lifecycle

---

## Workspace

Represents an isolated software project.

Each workspace manages:

* project files
* conversations
* settings
* logs
* AI agent state

The workspace is the central object within LAIOS.

---

## Agent Runtime

Manages AI agents.

Responsibilities:

* Create agents
* Destroy agents
* Suspend execution
* Resume execution
* Coordinate tool usage

Each agent maintains its own execution context.

---

## Model Runtime

Provides a unified interface for language model providers.

MVP support:

* Ollama

Future support:

* LM Studio
* llama.cpp
* OpenAI-compatible APIs
* OpenRouter

The rest of the application should remain independent of individual model providers.

---

## Tool Runtime

Executes tools on behalf of AI agents.

Supported tools for MVP:

* Filesystem
* Terminal

Future tools:

* Git
* Docker
* Python
* HTTP
* SQLite

All tools execute through the permission system.

---

## Permission Manager

Every privileged operation passes through the permission manager.

Permission categories include:

* Filesystem
* Terminal
* Network
* Environment Variables

Permission modes:

* Allow
* Ask
* Deny

No subsystem should bypass permission validation.

---

## Chat

Provides communication between users and AI agents.

Supports:

* Project conversations
* Agent conversations
* Conversation history

The chat system should remain independent of specific language models.

---

## Logging

Captures application events.

Categories include:

* System
* Agent
* Workspace
* Tool
* Model

Logging should be centralized.

---

## Storage

Responsible for persistent application data.

Storage includes:

* SQLite database
* Workspace metadata
* Configuration
* Logs

No module should access the database directly except through the storage layer.

---

## Configuration

Centralizes application configuration.

Configuration includes:

* Models
* UI
* Permissions
* Runtime options
* Workspace defaults

---

# Data Flow

Typical request flow:

```
User

↓

Desktop UI

↓

Application Layer

↓

Permission Manager

↓

Runtime Service

↓

Response

↓

UI Update
```

---

# Agent Execution Flow

```
User Request

↓

Agent

↓

Reasoning

↓

Tool Request

↓

Permission Check

↓

Tool Execution

↓

Result

↓

Response
```

Agents never access the operating system directly.

---

# Workspace Lifecycle

```
Create

↓

Open

↓

Initialize Services

↓

Load Configuration

↓

Load Conversations

↓

Load Agent State

↓

Ready
```

Closing a workspace persists all required state.

---

# Communication Principles

Subsystems communicate through explicit interfaces.

Avoid:

* shared mutable state
* hidden dependencies
* circular references

Communication should remain predictable and testable.

---

# Security Model

Security is based on explicit permission boundaries.

Principles:

* Least privilege
* User approval for privileged actions
* No unrestricted terminal execution
* No unrestricted filesystem access
* Secure storage of credentials

Every privileged action should be logged.

---

# Error Handling

Subsystems should fail gracefully.

Requirements:

* Recover where possible.
* Log every unexpected failure.
* Surface meaningful error messages.
* Avoid application crashes caused by module failures.

---

# Performance Goals

The MVP targets:

* Startup < 5 seconds
* Workspace loading < 2 seconds
* Responsive UI
* Low-overhead tool execution
* Efficient SQLite operations

---

# Architectural Constraints

The following constraints apply throughout the project:

* Desktop-first architecture.
* Local-first execution.
* Cross-platform compatibility.
* Feature-oriented repository structure.
* Modular subsystem design.
* Business logic isolated from UI.
* Explicit interfaces between modules.
* No unnecessary framework coupling.
* Documentation updated before major architectural changes.

---

# Future Architecture

The following subsystems are planned for future releases but are outside the MVP:

* Memory System
* Task Scheduler
* Plugin Runtime
* Model Router
* Git Runtime
* Embedded Code Editor
* File Explorer
* Workflow Engine
* Knowledge Index
* MCP Integration
* Remote Agent Execution

These modules should be designed as independent additions without requiring major changes to the existing architecture.

---

# Architectural Principles

Every implementation within LAIOS should adhere to these principles:

1. Keep modules independent.
2. Prefer composition over inheritance.
3. Design clear interfaces.
4. Minimize coupling.
5. Keep business logic out of the UI.
6. Prioritize maintainability over premature optimization.
7. Build incrementally while preserving extensibility.
8. Treat the workspace as the central abstraction of the system.

This document serves as the authoritative architectural reference for all future development of LAIOS.
