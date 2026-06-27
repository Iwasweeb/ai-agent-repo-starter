# Reviewer Checklist

Use this checklist when reviewing a pull request created by a human or AI coding agent.

## Scope

- [ ] The PR matches the issue, task brief, or owner instruction.
- [ ] Unrelated cleanup, formatting, or refactors are not mixed in.
- [ ] Sensitive areas such as auth, billing, database, deployment, DNS, and environment variables were not changed without approval.

## Public Safety

- [ ] No `.env` files, tokens, private keys, credentials, or production data are present.
- [ ] No customer names, private business details, internal URLs, or identifiable screenshots are present.
- [ ] Examples are generic, fictional, or placeholder-based.

## Verification

- [ ] At least one relevant check is reported.
- [ ] Failed or skipped checks are explained honestly.
- [ ] Manual testing notes are specific enough for another reviewer to understand.

## Documentation

- [ ] README, templates, and examples are consistent with the change.
- [ ] Links point to existing files.
- [ ] Handoff notes or project status files are updated when the change is non-trivial.

## Review Outcome

- [ ] Approve.
- [ ] Request changes.
- [ ] Comment only.

## Notes

- `[Reviewer notes]`
