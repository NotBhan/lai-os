# Database Schema

## Local AI Operating System (LAIOS)

**Version:** 0.1.0

---

# Purpose

This document defines the logical database schema for LAIOS.

The database is responsible for persisting workspace state, conversations, AI agents, settings, logs, and runtime metadata. The schema is designed to support the MVP while remaining extensible for future capabilities.

Each workspace owns its own SQLite database.

---

# Design Goals

The database should:

* Store all persistent workspace data.
* Maintain data integrity.
* Support efficient queries.
* Be resilient to crashes.
* Be extensible through schema migrations.
* Keep project source code outside the database.

---

# Database Overview

Each workspace contains a single SQLite database.

```
workspace/
├── workspace.db
├── config.json
├── logs/
├── cache/
└── ...
```

The database stores application metadata only. Source code remains on the filesystem.

---

# Entity Relationship Overview

```text
Workspace
│
├── Conversations
│     └── Messages
│
├── Agents
│
├── Models
│
├── Permissions
│
├── Logs
│
└── Settings
```

---

# Tables

## Workspace

Stores metadata describing the current workspace.

| Column       | Type     | Notes                    |
| ------------ | -------- | ------------------------ |
| id           | TEXT     | Primary Key (UUID)       |
| name         | TEXT     | Workspace name           |
| description  | TEXT     | Optional                 |
| project_path | TEXT     | Absolute project path    |
| created_at   | DATETIME | Creation time            |
| updated_at   | DATETIME | Last modification        |
| version      | TEXT     | Workspace schema version |

---

## Conversations

Stores conversation sessions.

| Column     | Type     |
| ---------- | -------- |
| id         | TEXT     |
| title      | TEXT     |
| created_at | DATETIME |
| updated_at | DATETIME |

One workspace contains many conversations.

---

## Messages

Stores individual chat messages.

| Column          | Type     |
| --------------- | -------- |
| id              | TEXT     |
| conversation_id | TEXT     |
| sender          | TEXT     |
| content         | TEXT     |
| created_at      | DATETIME |

Relationship:

```
Conversation
    │
    └── Messages
```

---

## Agents

Stores AI agent configurations.

| Column        | Type     |
| ------------- | -------- |
| id            | TEXT     |
| name          | TEXT     |
| description   | TEXT     |
| system_prompt | TEXT     |
| model_id      | TEXT     |
| enabled       | BOOLEAN  |
| created_at    | DATETIME |

---

## Models

Stores configured language models.

| Column       | Type    |
| ------------ | ------- |
| id           | TEXT    |
| provider     | TEXT    |
| name         | TEXT    |
| context_size | INTEGER |
| temperature  | REAL    |
| active       | BOOLEAN |

The MVP supports Ollama only, but the schema is provider-agnostic.

---

## Permissions

Stores persistent permission decisions.

| Column     | Type     |
| ---------- | -------- |
| id         | TEXT     |
| category   | TEXT     |
| resource   | TEXT     |
| decision   | TEXT     |
| created_at | DATETIME |

---

## Logs

Stores structured application logs.

| Column    | Type     |
| --------- | -------- |
| id        | TEXT     |
| category  | TEXT     |
| level     | TEXT     |
| message   | TEXT     |
| timestamp | DATETIME |

---

## Settings

Stores workspace-specific configuration.

| Column | Type |
| ------ | ---- |
| key    | TEXT |
| value  | TEXT |

The MVP uses a simple key-value model.

---

# Relationships

```text
Workspace
│
├── Conversations
│       │
│       └── Messages
│
├── Agents
│
├── Models
│
├── Permissions
│
├── Logs
│
└── Settings
```

---

# Primary Keys

All primary entities use UUIDs stored as `TEXT`.

Benefits:

* Globally unique identifiers.
* Easier synchronization in future versions.
* Stable references.

---

# Foreign Keys

| Parent        | Child    |
| ------------- | -------- |
| Conversations | Messages |
| Models        | Agents   |

Foreign key constraints should be enabled.

---

# Indexes

Recommended indexes:

| Table         | Index           |
| ------------- | --------------- |
| Messages      | conversation_id |
| Conversations | updated_at      |
| Logs          | timestamp       |
| Agents        | name            |
| Models        | provider        |

Indexes should support common lookup operations.

---

# Transactions

The following operations should execute within transactions:

* Workspace creation
* Conversation creation
* Agent creation
* Permission updates
* Workspace save
* Workspace restore

Transactions help maintain consistency during failures.

---

# Schema Versioning

The workspace schema includes a version identifier.

Migration strategy:

1. Detect schema version.
2. Apply required migrations.
3. Update version.
4. Continue startup.

All migrations should be idempotent.

---

# Data Retention

Persistent:

* Conversations
* Messages
* Agents
* Settings
* Logs
* Permissions

Temporary:

* Cache
* Runtime state

Temporary data should not be stored in the database unless persistence is required.

---

# Future Extensions

The schema is designed to accommodate additional tables, including:

* Tasks
* Memory
* Reflections
* Knowledge Index
* Git History
* Plugins
* Tool History
* Workflow Definitions

These tables are intentionally excluded from the MVP.

---

# Design Principles

The database exists to persist application state, not to replace the project filesystem.

The schema should remain:

* Simple
* Normalized where practical
* Extensible
* Efficient
* Easy to migrate

Application logic should interact with the database through dedicated storage services rather than direct queries from UI or business modules.
