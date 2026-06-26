# Implementation QA Workflow

This example describes a public-safe workflow for implementation testing, UAT preparation, and defect register maintenance.

## Scenario

A project team is preparing a queueing, kiosk, hardware, or operational system for user acceptance testing. The team needs clear templates for test cases, defects, verification evidence, and sign-off risks.

## Recommended Workflow

1. Define the implementation scope in plain language.
2. Create a test matrix for key workflows, hardware touchpoints, and user roles.
3. Maintain a defect register with severity, owner, reproduction steps, expected behavior, actual behavior, and status.
4. Use AI agents to draft templates, summarize test notes, and prepare issue text.
5. Keep humans responsible for acceptance decisions and production sign-off.

## Example Defect Register Fields

| Field | Purpose |
| --- | --- |
| Defect ID | Stable reference for discussion. |
| Area | Screen, device, integration, or workflow. |
| Severity | Impact level such as blocker, high, medium, or low. |
| Steps To Reproduce | Clear steps using public-safe sample data. |
| Expected Result | What should happen. |
| Actual Result | What happened instead. |
| Owner | Responsible team or role, not a private person if publishing. |
| Status | New, in progress, fixed, retest, closed, or deferred. |
| Evidence | Sanitized screenshot, log summary, or test note. |

## Agent Task Brief

```text
Objective:
Create a reusable UAT checklist and defect register template.

Allowed scope:
- Generic QA documentation
- Public-safe examples
- Reviewer checklist updates

Forbidden scope:
- Real customer names
- Production incident details
- Private hardware serial numbers
- Internal support contacts

Verification:
- Check that all sample data is fictional or placeholder-based.
- Confirm links point to existing template files.
```

## Review Focus

- Are severity definitions clear?
- Can another tester reproduce defects from the template?
- Are hardware and environment assumptions stated without exposing private details?
- Is sign-off separated from automated or AI-generated suggestions?
