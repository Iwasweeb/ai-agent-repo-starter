# AI Agent Repo Starter

**A public-safe toolkit for keeping AI-assisted software projects coordinated, reviewable, and easy to hand off.**

This repository is a lightweight GitHub template for developers who use Codex, Claude Code, ChatGPT, or other AI coding agents. It gives a project simple files for context handoff, branch discipline, pull request hygiene, verification notes, and reviewer checklists.

It does not include application code, private implementation details, production credentials, or stack-specific dependencies.

## The Problem

AI coding agents can move quickly, but projects get messy when context lives only in chat. Common failure modes include:

- Agents repeating discovery work because the current state is not written down.
- Branches and worktrees named too vaguely to review safely.
- Pull requests missing verification commands, risks, or handoff notes.
- Multiple agents changing the same area without a shared source of truth.
- Public repositories accidentally exposing private details in examples or docs.

This starter keeps the process small: put the important coordination rules next to the code, make every task easy to review, and preserve enough context for the next human or agent session.

## Who This Is For

- Solo developers using AI agents across multiple repositories.
- Students and builders turning real project experience into public-safe portfolio work.
- Small teams coordinating UI, backend, documentation, QA, and review work.
- Maintainers who want clearer GitHub issues, PRs, and verification reporting.
- Projects that need lightweight process without adopting a large project management system.

## What Is Included

- `AGENTS.md` for repository-level agent roles and operating rules.
- `PROJECT_STATUS.md` and `templates/project-status.md` for compact current-state tracking.
- `templates/session-handoff.md` for passing work between human and AI sessions.
- `templates/agent-task-brief.md` for defining a narrow task before an agent starts.
- `templates/pr-verification-note.md` for recording checks, risks, and skipped validation.
- `templates/reviewer-checklist.md` for PR review discipline.
- GitHub issue and pull request templates under `.github/`.
- Public-safe workflow examples under `examples/`.
- Sanitized case studies under `docs/public-safe-case-studies.md`.

## Quick Start

1. Create a new repository from this template or copy the files into an existing repo.
2. Read `AGENTS.md` and adjust the roles, branch naming rules, and safety boundaries.
3. Copy `templates/project-status.md` to `PROJECT_STATUS.md` if your repo does not already have one.
4. For each task, fill out `templates/agent-task-brief.md` before assigning work to an AI agent.
5. After a session, update `PROJECT_STATUS.md` and, when needed, write a `templates/session-handoff.md` note.
6. Open PRs with `.github/pull_request_template.md` and include one real verification command.

## Recommended Workflow

1. **Define the task.** Use `templates/agent-task-brief.md` to capture the objective, scope, forbidden changes, and expected verification.
2. **Create a clear branch.** Use names that describe the work, such as `docs/add-session-handoff-template` or `fix/login-error-message`.
3. **Keep the patch narrow.** The agent should inspect only the files needed for the task and avoid unrelated cleanup.
4. **Record handoff context.** Use `PROJECT_STATUS.md` for current state and `templates/session-handoff.md` when work continues in another session.
5. **Verify before review.** Use `templates/pr-verification-note.md` to state what was checked, what was skipped, and what risk remains.
6. **Review deliberately.** Use `templates/reviewer-checklist.md` to check scope, security, docs, tests, and public-safety concerns.

## Folder Structure

```text
.
|-- .github/
|   |-- ISSUE_TEMPLATE/
|   |   |-- bug_report.md
|   |   |-- feature_request.md
|   |   `-- task.md
|   `-- pull_request_template.md
|-- docs/
|   |-- github-rules.md
|   |-- public-safe-case-studies.md
|   `-- ui-backend-handoff.md
|-- examples/
|   |-- ai-agent-handoff-example.md
|   |-- implementation-qa-workflow.md
|   |-- mobile-app-migration-workflow.md
|   `-- nextjs-saas-agent-workflow.md
|-- templates/
|   |-- agent-handoff.md
|   |-- agent-task-brief.md
|   |-- pr-verification-note.md
|   |-- project-status.md
|   |-- reviewer-checklist.md
|   `-- session-handoff.md
|-- .markdownlint-cli2.jsonc
|-- AGENTS.md
|-- CHANGELOG.md
|-- CONTRIBUTING.md
|-- LICENSE
|-- PROJECT_STATUS.md
`-- README.md
```

## Example Use Cases

- A developer uses Codex for backend changes and Claude Code for UI polish, with `PROJECT_STATUS.md` as the shared current-state note.
- A Next.js SaaS project uses an agent task brief before editing auth, payments, or deployment-related files.
- A mobile migration project records provider assumptions, route workflow decisions, and skipped verification before moving between prototypes.
- A QA/UAT project tracks defect-register template changes, hardware test assumptions, and sign-off risks in PR notes.
- An open-source maintainer asks contributors to prove that examples are public-safe before merging docs.

See the `examples/` directory for copyable, sanitized workflows.

## Safety Rules

- Do not commit `.env` files, tokens, API keys, private keys, credentials, or production data.
- Do not include customer names, private business logic, real payment details, internal URLs, or deployment secrets in public examples.
- Do not silently change authentication, billing, deployment, database, DNS, or production configuration.
- Do not invent adoption metrics, customer claims, security claims, or production guarantees.
- Keep examples concrete enough to teach the workflow, but generic enough to publish safely.
- Record verification honestly. If a check was not run, say so.

## Roadmap

- Add more public-safe workflow examples for agent review, release notes, and design handoff.
- Add optional checklists for security-sensitive work such as auth, payments, and data migration.
- Add a small public-safety review guide for preparing portfolio repositories.
- Add examples for multi-agent branch/worktree coordination.
- Keep the toolkit framework-agnostic and dependency-free.

## Contributing

Contributions are welcome when they improve clarity, reuse, or safety. Please read `CONTRIBUTING.md` before opening an issue or pull request.

Good contributions are small, specific, public-safe, and easy to copy into another repository.

## License

This project is licensed under the terms in `LICENSE`.
