# Agent Workflow Rules

This file defines the default operating rules for AI-assisted development in this repository.

## Roles

### Human Owner

- Defines the objective, scope, and acceptance criteria.
- Approves architecture changes, broad rewrites, releases, and sensitive changes.
- Resolves conflicts between agents or reviewers.

### Codex / Backend Implementer

- Handles backend, API, data model, automation, build, and repository maintenance work.
- Keeps changes small and reports verification commands.
- Updates `PROJECT_STATUS.md` after meaningful changes.

### Claude / UI Implementer

- Handles UI layout, styling, component behavior, copy, and visual review.
- Coordinates with backend work through explicit data contracts and mock data.
- Avoids changing backend behavior unless explicitly assigned.

### Reviewer

- Reviews for correctness, scope control, security, verification, and maintainability.
- Checks that the PR explains what changed, how it was verified, and what risks remain.

## Hard Rules

- Make small patches only.
- Read `PROJECT_STATUS.md` before starting work.
- Update `PROJECT_STATUS.md` after meaningful changes.
- Do not perform broad rewrites without explicit Human Owner instruction.
- Do not commit secrets, tokens, private keys, credentials, or production data.
- Report the exact verification command used for each meaningful change.
- Do not silently change architecture, deployment, billing, authentication, or database behavior.
- Prefer clear handoff notes over hidden assumptions.

## Branch Naming

Use short, descriptive branch names with one of these prefixes:

- `docs/*` for documentation-only changes.
- `ui/*` for interface and visual changes.
- `api/*` for backend, API, or data contract changes.
- `fix/*` for bug fixes.
- `chore/*` for maintenance tasks.

Examples:

- `docs/add-agent-handoff-template`
- `ui/settings-empty-state`
- `api/add-user-preferences`
- `fix/login-error-message`
- `chore/update-issue-templates`
