# Example: UI / Backend Contract

This fictional contract helps a UI agent and backend agent agree on shape before implementation.

## Feature

Display a project activity summary on a dashboard.

## UI Needs

- Project name.
- Last updated timestamp.
- Current status.
- Three recent activity items.

## Proposed Response Shape

```json
{
  "project": {
    "id": "demo-project-001",
    "name": "Demo Project",
    "status": "in_review",
    "updatedAt": "2026-06-26T10:00:00Z"
  },
  "activity": [
    {
      "id": "activity-001",
      "label": "Draft handoff updated",
      "actor": "Demo User",
      "createdAt": "2026-06-26T09:30:00Z"
    }
  ]
}
```

## Backend Notes

- Return only fields needed by the dashboard.
- Use stable IDs.
- Keep timestamps in ISO 8601 format.
- Do not include private notes, credentials, or hidden reviewer comments.

## Open Questions

- Should `status` be a fixed enum?
- Should activity items include a type field for icons?
- How many activity items should the default response include?
