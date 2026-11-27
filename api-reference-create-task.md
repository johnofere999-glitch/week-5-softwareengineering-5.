# API Reference: Create Task

## Endpoint
`POST /api/v1/projects/{project_id}/tasks`

Creates a new task inside an existing project for an authenticated user. The endpoint validates required fields, assigns the task to the specified user, and returns the created task record with a generated ID and initial status.

## Request Headers

| Header | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | string | Yes | Bearer token for user authentication (`Bearer <access_token>`). |
| `Content-Type` | string | Yes | Must be `application/json`. |
| `Accept` | string | No | Preferred response format; defaults to `application/json`. |

## Path Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `project_id` | string | Yes | Unique identifier of the target project (for example, `proj_8921`). |

## Query Parameters
This endpoint does not use query parameters.

## Request Body Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | string | Yes | Short summary of the task (1 to 200 characters). |
| `description` | string | No | Detailed notes or acceptance criteria for the task. |
| `assignee_id` | string | Yes | User ID of the team member assigned to complete the task. |
| `due_date` | string | Yes | Target completion date in ISO 8601 date format (`YYYY-MM-DD`). |
| `priority` | string | Yes | Task urgency level. Allowed values: `low`, `medium`, `high`. |

## HTTP Response Codes

| Status Code | Meaning | When It Occurs |
| :--- | :--- | :--- |
| `201 Created` | Task created | The request is valid and the new task is saved to the project. |
| `400 Bad Request` | Invalid input | Required fields are missing, `priority` is not `low`/`medium`/`high`, or `due_date` is invalid. |
| `401 Unauthorized` | Authentication failed | The `Authorization` header is missing, malformed, expired, or invalid. |
| `403 Forbidden` | Access denied | The authenticated user lacks permission to create tasks in the project or assign to `assignee_id`. |
| `404 Not Found` | Resource not found | No project matches `project_id`, or `assignee_id` does not match an active user. |
| `422 Unprocessable Entity` | Semantic validation error | Field types match JSON rules, but business rules fail (for example, a past due date when disallowed). |
| `500 Internal Server Error` | Server failure | An unexpected database or service error prevents task creation. |

## Example Request

```json
{
  "title": "Set up staging database backup schedule",
  "description": "Configure automated daily snapshots at 02:00 UTC and verify restore logs.",
  "assignee_id": "usr_407",
  "due_date": "2026-12-05",
  "priority": "high"
}
