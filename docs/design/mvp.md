# MVP Specification

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the Minimum Viable Product (MVP) for LAIOS.

The MVP establishes the smallest complete version of the application that demonstrates the core vision of LAIOS: a local-first desktop environment for AI-assisted software development.

Anything not explicitly listed in this document is considered out of scope for version 0.1.

---

# MVP Goals

The MVP aims to validate the following hypotheses:

1. Developers can manage software projects through isolated workspaces.
2. Local AI models can be integrated into a desktop development environment.
3. AI agents can assist software development using controlled tool execution.
4. Tool execution can be secured through a permission-based runtime.
5. The platform architecture supports future expansion without major redesign.

The MVP is intended to validate architecture rather than maximize features.

---

# Success Criteria

The MVP is considered successful if a user can:

* Launch the application.
* Create and open workspaces.
* Connect to a local Ollama server.
* Download and manage local models.
* Create and configure AI agents.
* Chat with AI agents.
* Execute filesystem operations through AI.
* Execute terminal commands through AI.
* Approve or deny privileged actions.
* Persist workspace state between sessions.

---

# MVP Features

## Desktop Shell

The application shall provide:

* Native desktop window
* Responsive layout
* Sidebar navigation
* Main workspace area
* Activity panel
* Integrated terminal
* Status bar

---

## Workspace Management

Users shall be able to:

* Create workspaces
* Open workspaces
* Rename workspaces
* Delete workspaces
* View recent workspaces

Each workspace stores:

* Configuration
* Conversations
* Agent configuration
* Logs
* Metadata

---

## AI Chat

The MVP includes:

* Project chat
* Markdown rendering
* Code blocks
* Conversation history
* Streaming responses

Excluded:

* Voice
* Images
* Vision models
* Audio

---

## Agent Management

Users shall be able to:

* Create agents
* Delete agents
* Edit prompts
* Select models
* Enable or disable tools
* View agent status

Initial agent templates:

* Assistant
* Planner
* Coder
* Reviewer

Custom agents are supported.

---

## Model Management

Supported provider:

* Ollama

Users shall be able to:

* Detect running Ollama server
* List installed models
* Pull new models
* Delete models
* Select active model
* Configure inference parameters

Out of scope:

* Model routing
* Multiple providers
* Cloud synchronization

---

## Tool Runtime

The MVP supports:

Filesystem

Capabilities:

* Read files
* Write files
* Create files
* Delete files
* Rename files
* Create directories

---

Terminal

Capabilities:

* Execute commands
* Stream output
* Cancel execution
* Preserve session

---

## Permission System

Every privileged action requires permission.

Permission categories:

* Filesystem
* Terminal

Permission modes:

* Ask
* Allow Always
* Deny

Future categories are out of scope.

---

## Logging

The application records:

* Application events
* Agent actions
* Tool execution
* Permission decisions
* Errors

Logs are stored per workspace.

---

## Settings

Users may configure:

* Theme
* Ollama endpoint
* Default model
* Permission defaults
* Workspace location

---

# User Journey

A typical workflow:

```text
Launch Application
        │
        ▼
Create Workspace
        │
        ▼
Connect Ollama
        │
        ▼
Select Model
        │
        ▼
Create Agent
        │
        ▼
Open Chat
        │
        ▼
Agent Requests Tool
        │
        ▼
Permission Dialog
        │
        ▼
Execute Tool
        │
        ▼
Return Result
        │
        ▼
Persist Workspace
```

---

# User Interface

The MVP desktop layout consists of:

```text
+---------------------------------------------------------------+
| Menu Bar                                                      |
+---------------------------------------------------------------+
| Sidebar | Main Workspace                     | Activity Panel |
|         |                                    |               |
|         |                                    |               |
|         |                                    |               |
+---------------------------------------------------------------+
| Integrated Terminal                                         |
+---------------------------------------------------------------+
| Status Bar                                                   |
+---------------------------------------------------------------+
```

---

# Repository Scope

The MVP focuses on the following modules:

* App
* UI
* Workspace
* Agents
* Models
* Chat
* Tools
* Terminal
* Permissions
* Storage
* Logging
* Configuration

All other planned modules remain outside the MVP.

---

# Explicitly Out of Scope

The following features are intentionally excluded:

## AI

* Multi-agent collaboration
* Agent scheduling
* Autonomous workflows
* Memory systems
* Reflection
* Knowledge indexing
* Model routing

---

## Development

* Embedded code editor
* Git integration
* File explorer
* Plugin framework
* Workflow automation

---

## Platform

* Cloud synchronization
* Remote execution
* Mobile application
* Multi-device support
* Marketplace

---

## Models

* OpenRouter
* LM Studio
* llama.cpp
* OpenAI APIs

Only Ollama is supported.

---

# Technical Constraints

The MVP shall:

* Operate locally.
* Require no cloud account.
* Support Windows, Linux, and macOS.
* Store data using SQLite.
* Use Tauri 2 for the desktop shell.
* Use React and TypeScript for the frontend.
* Use Rust for backend services.

---

# Non-Functional Requirements

The MVP should target:

| Requirement        | Target                        |
| ------------------ | ----------------------------- |
| Startup Time       | < 5 seconds                   |
| Workspace Load     | < 2 seconds                   |
| Tool Startup       | < 200 ms overhead             |
| Offline Capability | Full (except model downloads) |
| Cross Platform     | Windows, Linux, macOS         |

---

# Acceptance Criteria

The MVP is complete when the following workflow succeeds without external tools:

1. Launch LAIOS.
2. Create a workspace.
3. Connect to Ollama.
4. Pull or select a model.
5. Create an AI agent.
6. Chat with the agent.
7. Execute a filesystem action through the permission system.
8. Execute a terminal command through the permission system.
9. Close the application.
10. Reopen the application and restore the workspace successfully.

If this workflow functions reliably, the MVP is considered complete.

---

# Post-MVP Roadmap

The following features become candidates for v0.2 and beyond:

* Embedded code editor
* Git integration
* File explorer
* Plugin system
* Memory subsystem
* Model router
* Multi-provider support
* Workflow engine
* Multi-agent orchestration
* Knowledge indexing
* Remote execution

These features must not delay completion of the MVP.
