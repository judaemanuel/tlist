# tlist — Activity Management Tool

## Project Overview

**tlist** is a task/todo management application.

- **Backend**: Java 21 + Spring Boot 3.x (REST API)
- **Frontend**: React 18+ (SPA)
- **Database**: PostgreSQL 16
- **Infrastructure**: Docker + Docker Compose

## Repository Structure

```
tlist/
├── backend/          # Spring Boot application
├── frontend/         # React application
├── docker-compose.yml
└── CLAUDE.md
```

## Backend (Java + Spring Boot)

- Package structure: `com.tlist`
- Build tool: Maven
- Key dependencies: Spring Web, Spring Data JPA, Spring Validation, PostgreSQL driver, Lombok
- API base path: `/api/v1`
- Port: `8080`

## Frontend (React)

- Package manager: npm
- Port: `5173` (Vite dev server)
- API base URL (dev): `http://localhost:8080/api/v1`

## Database (PostgreSQL)

- Database name: `tlist`
- Default credentials (dev only): `tlist` / `tlist`
- Port: `5432`

## Docker Compose Services

- `db` — PostgreSQL
- `backend` — Spring Boot app (depends on `db`)
- `frontend` — React app (depends on `backend`)

## Naming Conventions

### Backend (Java)

- Packages: `com.tlist.<layer>` — layers: `controller`, `service`, `repository`, `domain`, `dto`, `exception`, `config`
- Classes: PascalCase with role suffix — `TaskController`, `TaskService`, `TaskRepository`, `TaskEntity`, `TaskRequestDto`, `TaskResponseDto`
  - JPA entities use the `Entity` suffix (e.g., `TaskEntity`) to avoid IDE ambiguity when DTOs and entities share the same domain name
- Methods: camelCase, semantic — `findById`, `createTask`, `markAsDone`; Spring Data repos follow naming convention (`findByDoneTrue`, `findAllByOrderByCreatedAtDesc`)
- Constants: `SCREAMING_SNAKE_CASE`
- Custom exceptions: suffix `Exception` — `TaskNotFoundException`, `DuplicateTaskException`

### Database (SQL / Flyway)

- Tables and columns: `snake_case`, plural table names — `tasks`, `created_at`, `updated_at`
- Migration files: `V{n}__{description_snake}.sql`, no leading zeros — e.g., `V2__add_priority_to_tasks.sql`, `V10__add_users_table.sql`
- PKs: always `id BIGSERIAL PRIMARY KEY`
- FKs: `{singular_table}_id` — e.g., `user_id`, `category_id`
- Never alter existing migrations — always add a new version

### Frontend (React)

- Components: PascalCase, one per file — `TaskList.jsx`, `TaskItem.jsx`, `TaskForm.jsx`
- Custom hooks: `use` prefix — `useTasks.js`, `useTaskForm.js`
- Services/utilities: camelCase — `taskService.js`, `formatDate.js`
- Directory structure: `components/`, `hooks/`, `services/`, `pages/`
- Tests: prefer `.test.{js,jsx}` suffix co-located with the source file; `__tests__/` directory acceptable for shared test utilities

### REST API

- Resources: plural nouns — `/api/v1/tasks`
- Path params: camelCase in path variable names — `/tasks/{taskId}` (deliberate team choice over kebab-case)
- Query params: camelCase — `?orderBy=createdAt&done=false`
- Standard error response shape:

```json
{
  "timestamp": "2026-05-10T10:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Task not found with id: 42",
  "path": "/api/v1/tasks/42"
}
```

## Development Conventions

- DTOs for all API request/response bodies (never expose entities directly)
- Database migrations managed with Flyway (files in `backend/src/main/resources/db/migration`)
- Frontend communicates with backend only via REST API
- No secrets in source code — use `.env` files (never committed)

## Running Locally

```bash
docker compose up --build
```

Frontend: http://localhost:5173  
API: http://localhost:8080/api/v1  
