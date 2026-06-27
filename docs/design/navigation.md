# Navigation Design

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the navigation architecture of the LAIOS desktop application.

It specifies how users move between workspaces, modules, views, and tools while maintaining a consistent and efficient desktop experience.

The navigation model should minimize context switching and support both mouse-driven and keyboard-first workflows.

---

# Navigation Principles

The navigation system should be:

* Predictable
* Consistent
* Discoverable
* Keyboard-friendly
* Workspace-centric

Users should always know:

* Which workspace is active.
* Which module they are viewing.
* Which AI agents are active.
* Which model is selected.
* Where to find any feature.

---

# Navigation Hierarchy

The application is organized into four levels.

```text
Application
│
├── Workspace
│
├── Module
│
├── View
│
└── Action
```

Example:

```text
LAIOS
└── My Project
    └── Agents
        └── Planner
            └── Edit Configuration
```

---

# Primary Navigation

The Sidebar provides primary navigation.

MVP items:

* Dashboard
* Workspaces
* Chat
* Agents
* Models
* Logs
* Settings

Future items:

* Files
* Git
* Memory
* Plugins
* Tasks

---

# Workspace Navigation

The active workspace is always visible.

Users can:

* Create workspace
* Open workspace
* Switch workspace
* Close workspace
* View recent workspaces

Switching workspaces loads:

* Conversations
* Agent state
* Configuration
* Logs

---

# Module Navigation

Each sidebar item opens a dedicated module.

Example:

```text
Workspace
│
├── Chat
├── Agents
├── Models
├── Logs
└── Settings
```

Only one module is active at a time.

---

# Context Navigation

Some modules contain secondary navigation.

Example:

```text
Agents
│
├── Planner
├── Coder
├── Reviewer
└── Assistant
```

Selecting an item updates the Workspace Area without changing the active module.

---

# Breadcrumbs

The MVP does not include breadcrumb navigation.

The interface remains shallow enough that breadcrumbs are unnecessary.

Future versions may introduce breadcrumbs if deeper navigation is added.

---

# Menu Bar

The Menu Bar provides global commands.

Initial menus:

* File
* Workspace
* View
* Models
* Tools
* Settings
* Help

These menus contain actions rather than navigation.

---

# Context Menus

Context menus expose object-specific actions.

Examples:

Workspace:

* Rename
* Delete
* Open Folder

Agent:

* Edit
* Duplicate
* Pause
* Delete

Model:

* Set Active
* Pull Updates
* Remove

---

# Keyboard Navigation

Common actions should be accessible via keyboard.

Suggested shortcuts:

| Action                     | Shortcut             |
| -------------------------- | -------------------- |
| Command Palette *(future)* | Ctrl/Cmd + Shift + P |
| Search                     | Ctrl/Cmd + K         |
| New Workspace              | Ctrl/Cmd + N         |
| Open Workspace             | Ctrl/Cmd + O         |
| Settings                   | Ctrl/Cmd + ,         |
| Toggle Terminal            | Ctrl/Cmd + `         |
| Switch Sidebar             | Ctrl/Cmd + B         |

Platform-specific conventions should be respected.

---

# Search

The MVP includes a basic search for:

* Workspaces
* Conversations
* Models

Future versions may extend search to:

* Files
* Memory
* Logs
* Plugins
* Tasks

---

# Notifications

Notifications communicate events without interrupting navigation.

Examples:

* Agent completed task
* Model download finished
* Permission required
* Workspace saved
* Error occurred

Notifications should never change the current view automatically.

---

# Permission Requests

Permission dialogs appear as modal overlays.

The current workspace remains visible in the background.

Permission dialogs should display:

* Requesting agent
* Requested action
* Target resource
* Permission options

---

# Error Navigation

Errors should guide users toward resolution.

Where possible, provide actions such as:

* Retry
* Open Logs
* Open Settings
* View Details

Avoid dead-end error screens.

---

# Future Navigation

Future releases may introduce:

* Dockable panels
* Multiple windows
* Split views
* Command palette
* Workspace tabs
* Quick switcher
* Plugin-defined navigation

These features should extend the existing navigation model rather than replace it.

---

# Navigation Goals

The navigation system should enable users to:

* Reach any major feature within two interactions.
* Switch workspaces quickly.
* Understand their current context at a glance.
* Access common actions primarily through the keyboard.
* Navigate confidently without losing project context.

Navigation should remain simple for new users while scaling to support advanced workflows as LAIOS evolves.
