# ai-agent-repo-starter

A small, framework-agnostic starter kit for repositories that use AI coding agents.

This repository provides reusable documentation and GitHub workflow templates for teams that coordinate human owners, Codex-style backend agents, Claude-style UI agents, and reviewers across software projects.

It does not build an app, install dependencies, or assume a specific stack.

## Why Persistent Context Matters

AI coding agents work best when they can see the current objective, boundaries, recent decisions, known risks, and verification history. Without persistent context, each session may repeat discovery work, miss owner decisions, or make changes that do not match the project direction.

The files in this starter keep that context close to the code, easy to review, and simple to update.

## Who This Is For

- Solo developers using AI agents across multiple repositories.
- Small teams splitting UI, backend, review, and documentation work.
- Open-source maintainers who want clearer issue and PR discipline.
- Projects that need lightweight process without adding tooling.

## What Is Included

- `AGENTS.md` role and workflow rules for agent-assisted work.
- `PROJECT_STATUS.md` reusable current-state tracker.
- GitHub issue templates for tasks and bugs.
- A pull request template with verification and risk prompts.
- Documentation for repository hygiene and UI/backend handoff.
- Copyable templates for project status and agent handoff notes.

## How To Use This In A New Repo

Copy the files that match your workflow into the target repository, then edit the placeholders so they describe the real project. Keep the process small: update status when meaningful work happens, report verification commands in PRs, and keep patches easy to review.

## Simple Copy Checklist

- [ ] Copy `AGENTS.md`.
- [ ] Copy `PROJECT_STATUS.md` or `templates/project-status.md`.
- [ ] Copy `.github/pull_request_template.md`.
- [ ] Copy `.github/ISSUE_TEMPLATE/task.md`.
- [ ] Copy `.github/ISSUE_TEMPLATE/bug_report.md`.
- [ ] Copy any relevant files from `docs/`.
- [ ] Replace placeholders with project-specific facts.
- [ ] Commit the copied templates before starting feature work.

## Design Principles

- Small enough to understand in one sitting.
- Framework-agnostic by default.
- Written for public repositories.
- Focused on coordination, verification, and review discipline.
