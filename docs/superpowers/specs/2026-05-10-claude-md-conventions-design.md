# CLAUDE.md Conventions Design

**Date:** 2026-05-10  
**Project:** tlist  
**Scope:** Comprehensive conventions for CLAUDE.md — naming, commits, tests, DoD  
**Context:** Personal/sandbox project, trunk-based development, Java 21 + Spring Boot 3.x + React 18 + PostgreSQL 16

---

## 1. Naming Conventions

### Backend (Java)

- **Packages:** `com.tlist.<layer>` — layers: `controller`, `service`, `repository`, `domain`, `dto`, `exception`, `config`
- **Classes:** PascalCase with role suffix — `TaskController`, `TaskService`, `TaskRepository`, `TaskEntity`, `TaskRequestDto`, `TaskResponseDto`, `TaskNotFoundException`
- **Methods:** camelCase, semantic — `findById`, `createTask`, `markAsDone`; Spring Data repos follow naming convention (`findByDoneTrue`, `findAllByOrderByCreatedAtDesc`)
- **Constants:** `SCREAMING_SNAKE_CASE`
- **Custom exceptions:** suffix `Exception` — `TaskNotFoundException`, `DuplicateTaskException`

### Database (SQL / Flyway)

- Tables and columns: `snake_case`, plural table names — `tasks`, `created_at`, `updated_at`
- Migration files: `V{n}__{description_snake}.sql` — `V2__add_priority_to_tasks.sql`
- PKs: always `id BIGSERIAL PRIMARY KEY`
- FKs: `{singular_table}_id` — `user_id`, `category_id`
- Never alter existing migrations — always add a new version

### Frontend (React)

- Components: PascalCase, one per file — `TaskList.jsx`, `TaskItem.jsx`, `TaskForm.jsx`
- Custom hooks: `use` prefix — `useTasks.js`, `useTaskForm.js`
- Services/utilities: camelCase — `taskService.js`, `formatDate.js`
- Directory structure: `components/`, `hooks/`, `services/`, `pages/`
- Tests: `__tests__/` adjacent to the file, or `.test.{js,jsx}` suffix

### REST API

- Resources: plural nouns — `/api/v1/tasks`
- Path params: camelCase — `/tasks/{taskId}`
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

---

## 2. Commit Conventions

Follows **Conventional Commits** spec.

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
feat(backend)!: change task id type from Long to UUID

BREAKING CHANGE: task id is now UUID, existing clients must update path params
```

---

## 3. Quality Standards (Tests)

### Backend (JUnit 5 + Mockito)

Three test layers with distinct responsibilities:

| Layer | Annotation | What it tests | Mocked deps |
|---|---|---|---|
| Unit | `@ExtendWith(MockitoExtension.class)` | Service/domain logic in isolation | Repository, external deps |
| Slice | `@WebMvcTest` | Controller — serialization, validation, HTTP status | Service |
| Integration | `@SpringBootTest` + `@AutoConfigureMockMvc` | Full end-to-end flow | None — real DB (Testcontainers recommended) |

**Test method naming:**
```java
// Pattern: should<Result>_when<Condition>
shouldReturnTask_whenIdExists()
shouldThrowNotFoundException_whenIdNotFound()
shouldReturn400_whenTitleIsBlank()
```

**Coverage expectations:**
- Services: 80% line coverage, prioritizing error branches and edge cases
- Controllers: all happy paths + main error cases (400, 404)
- Repositories: only custom `@Query` methods need tests

### Frontend (Vitest + React Testing Library)

Dependencies to add:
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
- Test files in `__tests__/` adjacent to the source file

---

## 4. Definition of Done

Checklist applied to **every task before considering it complete**. Gate: before committing to main.

### Implementation
- [ ] Code follows naming conventions in this CLAUDE.md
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
