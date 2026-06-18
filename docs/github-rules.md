# GitHub Repository Hygiene

These recommendations help keep AI-assisted repositories understandable, reviewable, and safe.

## README

Keep the `README.md` current. It should explain what the project is, who it is for, how to run or use it, and where contributors should start.

## LICENSE

Add a license before encouraging public use. A missing license can make reuse unclear.

## Issue Templates

Use issue templates to collect the objective, context, acceptance criteria, and verification needs before work begins.

## Pull Request Template

Use a PR template that asks for summary, scope, changed files, verification, risks, screenshots for UI work, and follow-up tasks.

## Branch Naming

Use predictable branch prefixes:

- `docs/*`
- `ui/*`
- `api/*`
- `fix/*`
- `chore/*`

## Commit Messages

Prefer concise commit messages that describe the change:

- `docs: add project status template`
- `fix: clarify verification checklist`
- `chore: update issue template labels`

## Status Tracking

Keep a current status file such as `PROJECT_STATUS.md`. It should record the active objective, recent work, known issues, next safe action, verification history, and decisions.

## Avoiding Secrets

Never commit secrets, tokens, private keys, credentials, database dumps, or production data. Use environment variables and secret managers outside the repository.
