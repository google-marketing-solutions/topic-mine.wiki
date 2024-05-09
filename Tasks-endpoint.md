### `/tasks/<task_id>`

- Gets the status for a specific task id.
- Method: GET

#### Return examples:

HTTP code 200 OK:
```json
{
    "result": "completed",
    "status": "Task status (success/error)"
}
```

HTTP code 202 Accepted:
```json
{
    "status": "running"
}
```

HTTP code 404 NOT FOUND:
```json
{
    "error": "Task not found"
}
```