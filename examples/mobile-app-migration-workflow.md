# Mobile App Migration Workflow

This example shows how to plan an AI-assisted mobile app migration without exposing private app logic or operational data.

## Scenario

A team is moving a mobile workflow from a no-code or low-code prototype toward a more maintainable app structure. The app includes user roles, route-style workflows, document capture, maps, and a backend API.

## Migration Goals

- Keep the current user workflow understandable before changing technology.
- Separate provider-specific services behind clear interfaces.
- Preserve QA/UAT evidence during migration.
- Avoid copying private exports, credentials, or production data into a public repository.

## Agent Task Brief

```text
Objective:
Draft a public-safe migration checklist for a mobile workflow app.

Allowed scope:
- Documentation
- Generic provider abstraction notes
- QA checklist structure

Forbidden scope:
- Real app exports
- Production API endpoints
- Credentials or test accounts
- Customer-specific route or order data

Verification:
- Confirm all examples use placeholders.
- Confirm the checklist is understandable without private context.
```

## Suggested Migration Checklist

- Inventory screens, roles, and main workflows.
- Document data inputs and outputs using generic names.
- Identify provider-specific services such as OCR, maps, push notifications, and storage.
- Define a provider abstraction table with responsibilities and public-safe placeholders.
- Create a QA/UAT checklist before rewriting screens.
- Migrate one workflow at a time.
- Keep screenshots and sample data sanitized.

## Handoff Notes To Capture

- Current migration phase.
- Screens or workflows already documented.
- Provider decisions that are approved, rejected, or still unknown.
- Verification performed on sample data.
- Risks that require human owner approval.

## Public-Safety Notes

Do not publish real route data, driver names, customer addresses, access tokens, app export files, production API URLs, or screenshots containing identifiable operational data.
