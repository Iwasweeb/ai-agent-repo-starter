# UI / Backend Handoff Protocol

Use this checklist when UI and backend work are split across different people or AI agent sessions.

## Feature Name

- Name:
- Short description:

## Owner

- Human owner:
- UI owner:
- Backend owner:
- Reviewer:

## Data Contract

Describe the shape of the data the UI expects and the backend returns.

```json
{
  "id": "example-id",
  "status": "example-status"
}
```

## Mock Data

- Location:
- Purpose:
- Known differences from real data:

## API Route

- Method:
- Path:
- Request body:
- Response body:
- Error response:

## UI States

- Loading:
- Empty:
- Success:
- Error:
- Permission denied:

## Verification

- Backend command:
- UI command:
- Manual check:
- Remaining risk:
