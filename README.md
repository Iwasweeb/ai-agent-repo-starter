# ai-agent-repo-starter

**A lightweight repo starter for keeping Codex, Claude, and human reviewers aligned across AI-assisted software projects.**

`ai-agent-repo-starter` is a documentation-first starter kit for software repositories that use AI coding agents. It gives a project a small set of shared files for context, handoffs, issue discipline, pull requests, and safety rules without adding an app framework or dependencies.

## What Problem This Solves

AI-assisted projects can lose context quickly. One session may know the current goal, another may miss the latest decision, and reviewers may not see what was verified.

This starter keeps the important coordination notes inside the repo so Codex, Claude Code, other AI coding agents, and human reviewers can work from the same visible source of truth.

## Who It Is For

- Solo developers using AI agents across personal or public repositories.
- Students and builders turning ideas into reviewable software projects.
- Small teams splitting work between UI, backend, documentation, and review.
- Open-source maintainers who want lightweight issue and PR structure.
- Projects that need better handoffs without adopting a large process tool.

## What Is Included

- `AGENTS.md` for roles, boundaries, and agent workflow rules.
- `PROJECT_STATUS.md` for current objective, known issues, and verification history.
- `templates/agent-handoff.md` for compact session-to-session transfer.
- `templates/project-status.md` for copying the status pattern into another repo.
- `docs/github-rules.md` for branch, commit, and PR discipline.
- `docs/ui-backend-handoff.md` for coordinating UI and backend contracts.
- GitHub issue templates for bugs, feature requests, and focused tasks.
- A pull request template with scope, verification, and risk prompts.
- Public-safe examples showing how the templates can be adapted.

## Quick Start

1. Copy the files you need into your target repository.
2. Edit placeholders so they describe the real project.
3. Commit the starter files before beginning feature work.
4. Ask agents and reviewers to read `AGENTS.md` and `PROJECT_STATUS.md` first.
5. Keep verification notes and handoffs short, factual, and current.

For a minimal setup, copy:

- `AGENTS.md`
- `PROJECT_STATUS.md`
- `.github/pull_request_template.md`
- `.github/ISSUE_TEMPLATE/bug_report.md`
- `.github/ISSUE_TEMPLATE/feature_request.md`

## Recommended Workflow

1. The human owner writes the objective, boundaries, and acceptance criteria.
2. The implementer reads `AGENTS.md` and `PROJECT_STATUS.md` before editing.
3. Each change stays small enough to review in one sitting.
4. Pull requests include what changed, how it was verified, and what risk remains.
5. Meaningful decisions or blockers are reflected in the status or handoff notes.

## Folder Structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── task.md
│   └── pull_request_template.md
├── docs/
│   ├── github-rules.md
│   └── ui-backend-handoff.md
├── examples/
│   ├── mobile-app-agent-handoff.md
│   ├── nextjs-saas-handoff.md
│   └── ui-backend-contract-example.md
├── templates/
│   ├── agent-handoff.md
│   └── project-status.md
├── AGENTS.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── PROJECT_STATUS.md
└── README.md
```

## Example Use Cases

- Starting a new AI-assisted web app repo with clear agent rules.
- Handing a partially completed feature from Codex to Claude Code.
- Giving reviewers a consistent checklist for scope, tests, and risk.
- Keeping a student or solo-founder project organized across multiple sessions.
- Documenting a UI/backend contract before implementation begins.

## Safety Rules

- Do not commit secrets, tokens, private keys, credentials, `.env` files, or production data.
- Do not copy private source code, client data, or business-sensitive logic into examples.
- Do not let an AI agent change deployment, billing, database, authentication, or repo visibility without explicit approval.
- Keep examples fictional, minimal, and public-safe.
- Prefer small, reversible documentation updates over broad process rewrites.

## Roadmap

- Add more public-safe handoff examples for common project types.
- Add a release checklist for documentation-only starter repos.
- Improve templates based on real review feedback.
- Keep the starter framework-agnostic and dependency-free.

## Contributing

Contributions are welcome when they make the starter clearer, safer, or easier to reuse. Please keep changes focused and avoid adding framework-specific assumptions unless they are clearly useful as examples.

See `CONTRIBUTING.md` for the lightweight contribution process.

## License

This project is available under the MIT License. See `LICENSE` for details.
