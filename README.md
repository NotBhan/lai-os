# Local AI Operating System (LAIOS)

> A local-first desktop environment for AI-assisted software development.

---

## Overview

Local AI Operating System (LAIOS) is a cross-platform desktop application that enables developers to work with AI agents, local language models, and development tools inside a unified workspace.

Unlike traditional AI chat applications, LAIOS is designed around **software projects**, not conversations. It provides a persistent environment where AI agents can collaborate, execute tools, and assist throughout the software development lifecycle.

The project is built with a **desktop-first**, **local-first**, and **modular** philosophy, giving users complete control over their projects, models, and data.

---

## Vision

Create an extensible desktop platform where developers can:

* Manage AI-assisted software projects.
* Run multiple AI agents simultaneously.
* Execute tools through a secure permission system.
* Work entirely with local language models when desired.
* Build software inside a persistent AI-powered workspace.

---

## Key Features

### Workspace Management

* Create and manage isolated project workspaces.
* Store conversations, logs, configuration, and project metadata.
* Restore previous sessions.

---

### AI Agent Runtime

Run multiple specialized AI agents.

Examples:

* Planner
* Coder
* Reviewer
* Researcher
* Debugger
* Documentation Assistant

---

### Local Model Integration

Initial support:

* Ollama

Planned support:

* LM Studio
* llama.cpp
* OpenAI-compatible APIs
* OpenRouter

---

### Tool Runtime

Execute developer tools through controlled permissions.

MVP tools include:

* Filesystem
* Terminal

Future support:

* Git
* Docker
* Python
* HTTP
* SQLite

---

### Desktop Experience

Designed as a native desktop application.

Features include:

* Multi-workspace support
* Integrated terminal
* AI chat
* Activity monitoring
* Native notifications
* Cross-platform support

---

## MVP Scope

Version 0.1 focuses on validating the platform architecture.

Included:

* Desktop shell
* Workspace management
* AI chat
* Ollama integration
* Agent runtime
* Terminal integration
* Permission management
* SQLite persistence
* Logging
* Configuration system

---

## Technology Stack

| Layer        | Technology   |
| ------------ | ------------ |
| Desktop      | Tauri 2      |
| Backend      | Rust         |
| Frontend     | React        |
| Language     | TypeScript   |
| Styling      | Tailwind CSS |
| Components   | shadcn/ui    |
| Database     | SQLite       |
| Local Models | Ollama       |

---

## Repository Structure

```text
laios/
├── docs/
├── src/
├── assets/
├── scripts/
├── tests/
├── .github/
├── README.md
└── AGENTS.md
```

---

## Documentation

Core project documentation is located in the `docs/` directory.

* **Project Overview** – Vision, goals, and scope.
* **Architecture Context** – System architecture and module responsibilities.
* **Code Standards** – Engineering and coding conventions.
* **AI Workflow Rules** – AI-assisted development workflow.
* **UI Context** – User interface and experience guidelines.
* **Progress Tracker** – Current development status and roadmap.

---

## Development Principles

LAIOS follows several guiding principles:

* Desktop-first architecture.
* Local-first execution.
* Feature-oriented repository structure.
* Modular design.
* Secure by default.
* Documentation-driven development.
* AI-assisted development using the DOX hierarchy.

---

## Roadmap

### Phase 1

Project Foundation

* Documentation
* Repository structure
* Development environment

### Phase 2

Desktop Shell

* Window layout
* Navigation
* Workspace system

### Phase 3

Core Runtime

* AI agents
* Local models
* Terminal
* Permissions

### Phase 4

Developer Experience

* Code editor
* Git integration
* Task management

### Phase 5

Platform Expansion

* Memory system
* Plugin framework
* Model routing
* Workflow automation

---

## Status

Current Version:

**v0.1.0 (Planning)**

The project is currently in the architecture and documentation phase.

Implementation will begin after the project structure and DOX hierarchy are finalized.

---

## Contributing

Contribution guidelines will be provided in `CONTRIBUTING.md`.

Until then, development follows the documentation and DOX hierarchy defined in this repository.

---

## License

This project is licensed under the MIT License.

See the `LICENSE` file for details.
