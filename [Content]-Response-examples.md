HTTP code 202 Accepted:
```json
{
    "status": "accepted",
    "task_id": 2
}
```

HTTP code 409 CONFLICT:
```json
{
    "error": "Task already running"
}
```

HTTP code 400 BAD REQUEST:
```json
{
    "error": "Error message"
}
```

HTTP code 500 INTERNAL SERVER ERROR:
```json
{
    "error": "Error message"
}
```