# User Flows

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the primary user workflows within LAIOS.

User flows describe how users interact with the application to accomplish common tasks. These workflows serve as the reference for UI implementation, backend orchestration, and acceptance testing.

Each flow represents the intended behavior of the MVP.

---

# Design Principles

Every workflow should be:

* Predictable
* Minimal
* Consistent
* Recoverable
* Workspace-centric

Users should always know:

* Where they are.
* What the system is doing.
* What action is required next.

---

# Primary User Journey

The primary workflow for the MVP is:

```text
Launch Application
        │
        ▼
Open or Create Workspace
        │
        ▼
Workspace Loads
        │
        ▼
Select or Configure Model
        │
        ▼
Create or Select Agent
        │
        ▼
Begin Conversation
        │
        ▼
Agent Requests Tool
        │
        ▼
Permission Dialog
        │
        ▼
Tool Executes
        │
        ▼
Result Returned
        │
        ▼
Workspace Saved
```

This flow represents the minimum complete experience.

---

# Flow 1 — First Launch

```text
Launch Application
        │
        ▼
Welcome Screen
        │
        ▼
Choose Workspace Location
        │
        ▼
Configure Ollama Endpoint
        │
        ▼
Finish Setup
        │
        ▼
Open Dashboard
```

Outcome:

The application is ready for use.

---

# Flow 2 — Create Workspace

```text
Dashboard
        │
        ▼
New Workspace
        │
        ▼
Enter Name
        │
        ▼
Choose Project Directory
        │
        ▼
Create Workspace
        │
        ▼
Workspace Opens
```

Outcome:

A new isolated workspace is created.

---

# Flow 3 — Open Existing Workspace

```text
Dashboard
        │
        ▼
Recent Workspaces
        │
        ▼
Select Workspace
        │
        ▼
Load Metadata
        │
        ▼
Restore Session
        │
        ▼
Workspace Ready
```

Outcome:

The previous session is restored.

---

# Flow 4 — Connect a Model

```text
Workspace
        │
        ▼
Models
        │
        ▼
Detect Ollama
        │
        ▼
Select Installed Model
        │
        ▼
Save Configuration
```

If no model exists:

```text
Models
        │
        ▼
Pull Model
        │
        ▼
Download
        │
        ▼
Ready
```

Outcome:

A language model is available for use.

---

# Flow 5 — Create an Agent

```text
Workspace
        │
        ▼
Agents
        │
        ▼
Create Agent
        │
        ▼
Enter Name
        │
        ▼
Assign Model
        │
        ▼
Configure Tools
        │
        ▼
Save
```

Outcome:

A new AI agent is available within the workspace.

---

# Flow 6 — Chat with an Agent

```text
Workspace
        │
        ▼
Open Chat
        │
        ▼
Select Agent
        │
        ▼
Enter Prompt
        │
        ▼
Model Generates Response
        │
        ▼
Conversation Saved
```

Outcome:

The conversation is persisted within the workspace.

---

# Flow 7 — Tool Execution

```text
Agent
        │
        ▼
Tool Request
        │
        ▼
Permission Manager
        │
        ▼
User Decision
        │
 ┌──────┴──────┐
 │             │
Allow        Deny
 │             │
 ▼             ▼
Execute     Return Error
 │
 ▼
Return Result
```

Outcome:

The requested tool is executed only after permission is granted.

---

# Flow 8 — Filesystem Operation

```text
Agent
        │
        ▼
Read File
        │
        ▼
Permission Check
        │
        ▼
Filesystem
        │
        ▼
Content Returned
```

Write operations follow the same flow.

---

# Flow 9 — Terminal Execution

```text
Agent
        │
        ▼
Execute Command
        │
        ▼
Permission Dialog
        │
        ▼
Terminal Runtime
        │
        ▼
Stream Output
        │
        ▼
Command Completes
```

The user may cancel execution at any time.

---

# Flow 10 — Close Workspace

```text
Close Workspace
        │
        ▼
Save State
        │
        ▼
Flush Logs
        │
        ▼
Persist Database
        │
        ▼
Return to Dashboard
```

Outcome:

The workspace is safely closed.

---

# Flow 11 — Exit Application

```text
Exit
        │
        ▼
Save Active Workspace
        │
        ▼
Terminate Agents
        │
        ▼
Close Tool Sessions
        │
        ▼
Shutdown Application
```

Outcome:

All workspace state is preserved.

---

# Error Recovery

If an operation fails:

```text
Operation
        │
        ▼
Error
        │
        ▼
Display Cause
        │
        ▼
Retry or Cancel
```

Errors should never leave the application in an inconsistent state.

---

# Future User Flows

The following workflows are planned for future versions:

* Git operations
* Plugin installation
* Memory management
* Multi-agent collaboration
* Task scheduling
* Knowledge indexing
* Workflow automation
* Remote execution

These workflows are intentionally excluded from the MVP.

---

# Acceptance Criteria

Each user flow is considered complete when:

* Every step is implemented.
* Error handling is defined.
* Required permissions are enforced.
* Workspace state remains consistent.
* The workflow completes without requiring external tools.

These user flows serve as the functional blueprint for implementing the MVP and should be used as the basis for UI design, backend orchestration, and end-to-end testing.
