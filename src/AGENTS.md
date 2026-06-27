# Purpose

Owns the implementation of LAIOS.

Every source file under this directory must follow the project architecture and engineering standards.

---

# Ownership

Owns:

- Application source code
- Business logic
- UI implementation
- Runtime services
- Shared libraries

Does not own:

- Documentation
- Build scripts
- Tests

---

# Local Contracts

- Follow the feature-first repository structure.
- Keep modules independent.
- Keep business logic separate from presentation logic.
- Respect architectural boundaries defined in the documentation.
- Do not introduce cross-feature dependencies without justification.

---

# Work Guidance

- Implement the smallest complete solution.
- Prefer composition over duplication.
- Keep interfaces explicit.
- Avoid premature abstraction.

---

# Verification

- Project builds successfully.
- Formatting passes.
- Existing tests continue to pass.

---

# Child DOX Index

Future child AGENTS.md files may exist for:

- app/
- ui/
- workspace/
- agents/
- models/
- tools/
- terminal/
- chat/
- permissions/
- storage/
- logging/
- shared/
- config/
