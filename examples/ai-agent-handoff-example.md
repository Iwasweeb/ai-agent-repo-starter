# AI Agent Handoff Example

This example shows a public-safe handoff between two AI-assisted development sessions. It uses generic project details and avoids private code, credentials, customer names, and production deployment data.

## Objective

Continue a documentation-only task that improves the repository workflow for AI coding agents.

## Current State

- Branch: `docs/improve-agent-handoff`
- Last known good commit: `[commit-hash]`
- Relevant files:
  - `AGENTS.md`
  - `PROJECT_STATUS.md`
  - `templates/session-handoff.md`
  - `.github/pull_request_template.md`
- Related issue or PR: `#[issue-number]`

## What Changed

- Added a session handoff template with objective, current state, verification, and risk sections.
- Updated the PR template so reviewers can see what was checked and what remains uncertain.
- Kept the change documentation-only.

## What Remains

- Review the wording for clarity.
- Confirm links in the README point to existing files.
- Run one markdown-focused verification command.

## Constraints

- Do not add application code.
- Do not include private repository names, production URLs, credentials, or customer data.
- Do not push until the human owner reviews the diff.

## Verification Already Run

| Command | Result | Notes |
| --- | --- | --- |
| `git diff --check` | Passed | No whitespace errors reported. |

## Risks And Unknowns

- Markdown linting has not been run.
- The repository owner may want a different branch naming convention.

## Suggested Next Action

Open a draft PR and ask for review of the template structure before adding more examples.
