# Application Layout

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the visual structure and layout of the LAIOS desktop application.

It describes the organization of windows, panels, navigation, and workspace components while remaining independent of implementation details.

The layout is designed to provide an IDE-like experience optimized for AI-assisted software development.

---

# Design Goals

The application layout should:

* Prioritize project workspaces over conversations.
* Keep AI activity visible at all times.
* Minimize context switching.
* Support keyboard-first workflows.
* Scale from small laptops to ultrawide monitors.
* Remain responsive while supporting future expansion.

---

# Primary Window

The MVP consists of a single desktop window.

```text
+─────────────────────────────────────────────────────────────────────────────+
│ Menu Bar                                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Sidebar │ Workspace                                  │ Activity             │
│         │                                            │                      │
│         │                                            │                      │
│         │                                            │                      │
│         │                                            │                      │
├─────────┴────────────────────────────────────────────┴──────────────────────┤
│ Terminal                                                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│ Status Bar                                                                   │
+─────────────────────────────────────────────────────────────────────────────+
```

The layout is divided into five primary regions.

---

# Menu Bar

The Menu Bar provides application-level actions.

Primary menus:

* File
* Workspace
* View
* Models
* Tools
* Settings
* Help

Responsibilities:

* Application commands
* Global shortcuts
* Workspace operations
* Preferences

The Menu Bar should remain minimal.

---

# Sidebar

The Sidebar provides navigation between application modules.

Initial sections:

* Workspaces
* Chat
* Agents
* Models
* Files *(future)*
* Logs
* Settings

Responsibilities:

* Navigation
* Workspace switching
* Quick access to major modules

The Sidebar remains visible throughout the application.

---

# Workspace Area

The Workspace Area is the primary working region.

It displays the currently selected module.

Examples:

* Project Chat
* Agent Management
* Model Manager
* Workspace Settings

Only one primary view is displayed at a time.

Future versions may support split views.

---

# Activity Panel

The Activity Panel provides real-time system visibility.

Displayed information includes:

* Running agents
* Active model
* Tool execution
* Current tasks
* Notifications
* Errors
* Permission requests

The panel should update automatically.

Users should never lose awareness of AI activity.

---

# Terminal

The Terminal is integrated into the application.

Capabilities:

* Multiple sessions
* Streaming output
* Scrollback history
* Command cancellation

The terminal may be collapsed but should remain quickly accessible.

---

# Status Bar

The Status Bar communicates application status.

Information displayed:

* Active workspace
* Selected model
* Agent count
* Connection status
* Background activity

Future versions may display:

* CPU usage
* Memory usage
* Token statistics

---

# Workspace Views

The Workspace Area hosts multiple views.

## Chat

Primary interface for interacting with AI agents.

Features:

* Markdown
* Code blocks
* Attachments *(future)*
* Conversation history

---

## Agent Manager

Displays:

* Available agents
* Status
* Assigned models
* Enabled tools

Allows:

* Create
* Edit
* Delete
* Pause
* Resume

---

## Model Manager

Displays:

* Installed models
* Active model
* Download progress
* Model information

Supports:

* Pull
* Delete
* Configure

---

## Workspace Settings

Allows configuration of:

* Name
* Description
* Storage
* Default model
* Permissions

---

# Window Behavior

The application should support:

* Native resizing
* Maximized mode
* Minimum window size
* High DPI scaling

The MVP does not support multiple windows.

---

# Responsive Behavior

The layout adapts to available width.

## Large Displays

All panels remain visible.

---

## Medium Displays

Activity Panel may collapse.

---

## Small Displays

Sidebar becomes collapsible.

Terminal may be hidden by default.

---

# Future Expansion

The layout should support future additions without major redesign.

Examples:

* Embedded code editor
* File explorer
* Git panel
* Plugin panels
* Memory browser
* Visual task graph
* Multiple workspaces
* Dockable panels
* Split views

Future components should integrate naturally into the existing layout.

---

# Layout Principles

The application should always communicate:

* Where the user is.
* What the AI is doing.
* Which workspace is active.
* Which model is being used.
* Which tools are executing.

No critical system activity should be hidden from the user.

---

# Design Constraints

The layout must remain:

* Consistent
* Predictable
* Efficient
* Extensible

User productivity takes precedence over visual complexity.

The interface should feel closer to a modern IDE than to a messaging application, reinforcing LAIOS as a desktop environment for AI-assisted software development.
