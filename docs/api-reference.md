# API reference

TaskFlow exposes a small REST API. Every request needs an API token in the
`Authorization` header.

## List tasks

```
GET /api/v1/tasks
```

Returns all tasks for the current user.

## Create a task

```
POST /api/v1/tasks
{ "title": "Write the docs", "assignee": "sam" }
```

## Update a task

```
PATCH /api/v1/tasks/{id}
{ "state": "done" }
```

## Delete a task

```
DELETE /api/v1/tasks/{id}
```

!!! warning "Rate limit"
    The API allows 100 requests per minute. Beyond that you receive a
    `429 Too Many Requests` response.
