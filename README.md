# Laboratory Work 6 — Spring Boot Task API

Spring Boot 3.2 REST API for tasks with Bean Validation and a global exception handler.

## Project layout
- `com.example.models` — `Task`, `CreateTaskRequest` (Jakarta validation annotations)
- `com.example.repositories` — `InMemoryTaskRepository` (`ConcurrentHashMap`)
- `com.example.services` — `TaskService`
- `com.example.controllers` — `TaskController`, `GlobalExceptionHandler`

## Endpoints (`/api/tasks`)
| Method | Path | Description |
|---|---|---|
| GET | `` | list tasks |
| GET | `/{id}` | get task |
| POST | `` | create task (201) |
| PUT | `/{id}` | update task |
| PATCH | `/{id}/toggle` | toggle completion |
| DELETE | `/{id}` | delete task (204) |
| GET | `/completed` | completed tasks |
| GET | `/pending` | pending tasks |
| GET | `/high-priority` | priority > 3 |

## Run
```bash
./gradlew bootRun
```
Validation example: `POST /api/tasks` with `{"title":"","priority":10}` returns HTTP 400.
