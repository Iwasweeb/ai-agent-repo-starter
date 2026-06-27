# Next.js SaaS Agent Workflow

This example describes a generic AI-assisted workflow for a SaaS-style web application. It is intentionally public-safe and does not include real secrets, private deployment details, or proprietary implementation logic.

## Scenario

A small team is improving a web app with landing pages, authentication, subscription or checkout planning, and deployment previews. The team uses AI agents for scoped implementation and humans for product decisions, review, and release approval.

## Recommended Files

- `AGENTS.md` for roles, forbidden changes, and branch rules.
- `PROJECT_STATUS.md` for current project state.
- `templates/agent-task-brief.md` before each agent session.
- `templates/pr-verification-note.md` before opening a PR.
- `.github/pull_request_template.md` for review consistency.

## Example Task Brief

```text
Objective:
Improve the pricing page copy and add a public-safe FAQ section.

Allowed scope:
- Marketing copy
- Static page layout
- Documentation updates if behavior changes

Forbidden scope:
- Authentication logic
- Billing provider configuration
- Environment variables
- Production deployment settings

Verification:
- Run the project formatter or markdown check.
- Manually inspect the changed page in a local or preview environment when available.
```

## Branch Pattern

Use a narrow branch name, for example:

```text
docs/update-pricing-page-copy
```

or, for code work:

```text
ui/add-pricing-faq-section
```

## PR Review Focus

- Does the PR stay inside the approved scope?
- Are auth, billing, database, and deployment files untouched unless explicitly approved?
- Does the PR explain the verification command and result?
- Are all examples and screenshots free of private customer data?
- Are skipped checks listed clearly?

## Public-Safety Notes

Use placeholders for payment providers, environment variables, deployment targets, and customer references. Do not include real API keys, webhook URLs, internal hostnames, private roadmap details, or production configuration.
