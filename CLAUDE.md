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

## Commit Conventions

Follows [Conventional Commits](https://www.conventionalcommits.org/) spec.

### Format

```
<type>(<scope>): <description>

[optional body]
[optional footer: BREAKING CHANGE or refs]
```

### Types

| Type | When to use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code change with no behavior change |
| `test` | Adding or adjusting tests |
| `chore` | Build, deps, config, CI |
| `docs` | Documentation only |
| `style` | Formatting, no logic |
| `perf` | Performance improvement |

### Project Scopes

- `backend` — Spring Boot changes
- `frontend` — React changes
- `db` — Flyway migrations
- `infra` — Docker, docker-compose, CI
- `deps` — dependency updates

### Rules

- Description in English, imperative mood, no period — `add task creation endpoint`
- Max 72 characters on first line
- Body used when the "why" is not obvious from the title
- `BREAKING CHANGE:` in footer for API-incompatible changes

### Examples

```
feat(backend): add task creation endpoint
fix(frontend): correct done toggle state update
chore(db): add index on tasks.done column
refactor(backend): extract TaskMapper from TaskService
test(backend): add integration tests for TaskController
```

## Quality Standards

### Backend Tests (JUnit 5 + Mockito)

Three layers with distinct responsibilities:

| Layer | Annotation | What it tests | Mocked deps |
|---|---|---|---|
| Unit | `@ExtendWith(MockitoExtension.class)` | Service/domain logic in isolation | Repository, external deps |
| Slice | `@WebMvcTest` | Controller — serialization, validation, HTTP status | Service |
| Integration | `@SpringBootTest` + `@AutoConfigureMockMvc` | Full end-to-end flow | None — real DB (Testcontainers) |

**Test method naming:**

```java
// should<Result>_when<Condition>
shouldReturnTask_whenIdExists()
shouldThrowNotFoundException_whenIdNotFound()
shouldReturn400_whenTitleIsBlank()
```

**Coverage expectations:**

- Services: 80% line coverage, prioritizing error branches and edge cases
- Controllers: all happy paths + main error cases (400, 404)
- Repositories: only custom `@Query` methods need tests

### Frontend Tests (Vitest + React Testing Library)

Required dev dependencies:

```json
{
  "vitest": "^1.x",
  "@testing-library/react": "^14.x",
  "@testing-library/user-event": "^14.x",
  "jsdom": "^24.x",
  "msw": "^2.x"
}
```

| Layer | What it tests |
|---|---|
| Component | Rendering, user interactions, visual states |
| Hook | State logic and side effects in isolation |
| Service | API request/response mapping |

**Rules:**

- Test behavior, not implementation — no testing of internal state or private methods
- API mocks via `msw` (Mock Service Worker) for components that call the backend
- Test files co-located with source using `.test.{js,jsx}` suffix; `__tests__/` for shared test utilities

## Definition of Done

Checklist applied to every task before considering it complete. Gate: before committing to `main`.

### Implementation

- [ ] Code follows naming conventions defined in this file
- [ ] No `TODO`, `FIXME`, or commented-out code left behind
- [ ] No hardcoded sensitive data (credentials, tokens, production URLs)
- [ ] DTOs used in all endpoints — entities never exposed directly

### Tests

- [ ] Happy path covered by a test
- [ ] Relevant error scenarios covered (404, 400, validations)
- [ ] All existing tests passing (`mvn test` / `npm test`)

### Quality

- [ ] Clean build with no unnecessary warnings
- [ ] Flyway migration created for any schema change (never alter existing migrations)
- [ ] New endpoint documented with request/response example in commit body (until Swagger is added)

### Git

- [ ] Commit follows Conventional Commits
- [ ] Correct scope used (`backend`, `frontend`, `db`, `infra`)
- [ ] One commit per logical unit of work — no `WIP` commits on main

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
