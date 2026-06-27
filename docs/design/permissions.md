# Permission System

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the Permission System for LAIOS.

The Permission System protects users by controlling how AI agents access operating system resources. Every privileged operation must be explicitly authorized before execution.

The Permission Manager serves as the security gateway between AI agents and the Tool Runtime.

---

# Design Goals

The Permission System should:

* Protect the user's system.
* Prevent unauthorized operations.
* Give users complete control over AI actions.
* Provide transparent permission decisions.
* Support future permission categories without architectural changes.

---

# Security Philosophy

AI agents are **not trusted** by default.

Agents may request capabilities, but they never receive direct access to operating system resources.

Every privileged action follows this sequence:

```text
Agent
    │
    ▼
Permission Manager
    │
 ┌──┴────────────┐
 │               │
Allow         Deny
 │               │
 ▼               ▼
Tool Runtime   Error
```

---

# Permission Categories

## MVP

### Filesystem

Controls:

* Read files
* Write files
* Delete files
* Rename files
* Create directories

---

### Terminal

Controls:

* Execute commands
* Kill processes
* Read terminal output

---

## Future Categories

Future versions may introduce:

* Git
* Docker
* Network
* HTTP
* SQLite
* Clipboard
* Browser
* Environment Variables
* Plugin APIs

These are outside the MVP.

---

# Permission Modes

Each permission can be granted using one of the following modes.

| Mode          | Description                              |
| ------------- | ---------------------------------------- |
| Ask           | Prompt the user every time               |
| Allow Once    | Allow only the current request           |
| Allow Session | Allow until the workspace closes         |
| Always Allow  | Persist the permission for the workspace |
| Deny          | Reject the request                       |

The MVP may omit **Allow Session** if implementation complexity outweighs its benefit.

---

# Permission Flow

Every request follows the same lifecycle.

```text
Agent
    │
    ▼
Tool Request
    │
    ▼
Permission Manager
    │
 ┌──┼───────────────┐
 │  │               │
Ask Allow        Deny
 │  │               │
 ▼  ▼               ▼
User Execute    Error
```

---

# Permission Request

Every request includes:

| Field     | Description                        |
| --------- | ---------------------------------- |
| Agent     | Requesting agent                   |
| Workspace | Active workspace                   |
| Tool      | Requested tool                     |
| Action    | Requested operation                |
| Resource  | Target file, directory, or command |
| Timestamp | Request time                       |

---

# Permission Dialog

The user should see:

* Requesting agent
* Requested action
* Target resource
* Explanation
* Permission options

Example:

```text
Planner requests permission

Action:
Read file

Target:
/home/user/project/main.rs

[ Allow Once ]
[ Always Allow ]
[ Deny ]
```

The dialog should clearly explain what will happen.

---

# Permission Storage

Persistent decisions are stored per workspace.

Examples:

```text
Workspace A

Read:
/src/**

Always Allow
```

```text
Workspace B

Read:
/config/**

Ask
```

Permissions do not automatically transfer between workspaces.

---

# Permission Rules

Permissions should be evaluated in the following order:

1. Workspace-specific rule
2. Global default
3. Prompt the user

The first matching rule applies.

---

# Filesystem Rules

Filesystem permissions may eventually support path-based rules.

Examples:

* Entire project directory
* Single file
* Directory subtree

The MVP may initially implement project-wide permissions only.

---

# Terminal Rules

Terminal execution requires explicit approval.

The Permission Manager should display:

* Command
* Working directory
* Environment (if modified)

Example:

```text
Command:

cargo build

Working Directory:

~/projects/laios
```

---

# Denied Requests

When a request is denied:

* The tool is not executed.
* The agent receives a structured error.
* The denial is logged.
* The application continues normally.

---

# Logging

Every permission event should be recorded.

Log entries include:

* Agent
* Workspace
* Tool
* Requested action
* Decision
* Timestamp

Sensitive values should not be written to logs.

---

# Security Principles

The Permission System follows:

* Least privilege
* Explicit consent
* Workspace isolation
* Auditable actions
* User control

No AI agent should bypass the Permission Manager.

---

# Future Extensions

Future versions may include:

* Time-limited permissions
* Conditional permissions
* Permission groups
* Organizational policies
* Plugin-defined permissions
* Permission analytics

These enhancements should build upon the existing permission model.

---

# Design Principles

The Permission System is the primary security boundary of LAIOS.

Every privileged operation must pass through the Permission Manager before reaching the Tool Runtime. By centralizing authorization, LAIOS ensures that users retain full control over AI actions while maintaining a consistent, auditable, and extensible security model.
