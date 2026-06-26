# Contributing

Thank you for considering a contribution. This project is intentionally lightweight, so the best contributions are clear, focused, public-safe, and easy to reuse in another repository.

## Good Contributions

- Clearer wording in README, docs, templates, or examples.
- New public-safe workflow examples.
- Improvements to issue templates, PR templates, or reviewer checklists.
- Small fixes that make the toolkit easier to copy into real projects.

## Public-Safety Requirements

Do not include:

- `.env` files, tokens, API keys, private keys, credentials, or production data.
- Customer names, private business details, internal URLs, or private deployment targets.
- Real payment, auth, database, webhook, or infrastructure configuration.
- Screenshots, logs, exports, or examples that reveal identifiable private information.
- Claims about adoption, customers, revenue, stars, downloads, or production use unless they are verifiable in the repository.

Use placeholders such as `[project-name]`, `[provider]`, `[command]`, and `[example-url]` when a real value would be sensitive.

## Opening Issues

Use an issue when you want to report a problem, request a new template, or propose a documentation improvement.

Please include:

- The workflow problem you are trying to solve.
- Who would use the change.
- Why the existing templates are not enough.
- Any public-safe example text that would help.

## Opening Pull Requests

Before opening a PR:

- Keep the change focused on one idea.
- Explain what changed and why.
- List the files changed.
- Include the verification command or manual check you ran.
- Call out skipped checks, risks, or follow-up work.
- Confirm the change does not introduce secrets or private details.

Small PRs are preferred. A good PR should be easy to review in one sitting.

## Proposing New Templates

Open an issue first if the new template changes the scope of the toolkit. Describe the intended workflow, expected user, and how the template should be verified.

New templates should stay framework-agnostic unless there is a strong reason to include a stack-specific example.

## Review Expectations

Reviewers should check:

- Scope control.
- Public safety.
- Link correctness.
- Markdown readability.
- Honest verification reporting.
- Whether the contribution remains useful without private context.
