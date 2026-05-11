# CLAUDE.md Conventions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the existing CLAUDE.md with a comprehensive version covering naming conventions, commit standards, test quality standards, and a Definition of Done checklist.

**Architecture:** Single file edit — the existing `CLAUDE.md` is rewritten in-place. All new content comes directly from the approved spec at `docs/superpowers/specs/2026-05-10-claude-md-conventions-design.md`. No code changes, no dependency installs, no test runs needed.

**Tech Stack:** Markdown only.

---

## Files

- Modify: `CLAUDE.md` — full rewrite adding 4 new sections while preserving existing content

---

### Task 1: Add Naming Conventions section

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Read the current CLAUDE.md to understand existing structure**

Note the current sections:
- `## Project Overview`
- `## Repository Structure`
- `## Backend (Java + Spring Boot)`
- `## Frontend (React)`
- `## Database (PostgreSQL)`
- `## Docker Compose Services`
- `## Development Conventions`
- `## Running Locally`

- [ ] **Step 2: Insert `## Naming Conventions` immediately before `## Development Conventions`**

```markdown
## Naming Conventions

### Backend (Java)

- Packages: `com.tlist.<layer>` — layers: `controller`, `service`, `repository`, `domain`, `dto`, `exception`, `config`
- Classes: PascalCase with role suffix — `TaskController`, `TaskService`, `TaskRepository`, `TaskEntity`, `TaskRequestDto`, `TaskResponseDto`
- Methods: camelCase, semantic — `findById`, `createTask`, `markAsDone`; Spring Data repos follow naming convention (`findByDoneTrue`, `findAllByOrderByCreatedAtDesc`)
- Constants: `SCREAMING_SNAKE_CASE`
- Custom exceptions: suffix `Exception` — `TaskNotFoundException`, `DuplicateTaskException`

### Database (SQL / Flyway)

- Tables and columns: `snake_case`, plural table names — `tasks`, `created_at`, `updated_at`
- Migration files: `V{n}__{description_snake}.sql` — e.g., `V2__add_priority_to_tasks.sql`
- PKs: always `id BIGSERIAL PRIMARY KEY`
- FKs: `{singular_table}_id` — e.g., `user_id`, `category_id`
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
```

- [ ] **Step 3: Verify insertion is correct**

Run:
```bash
grep "^## " CLAUDE.md
```
`## Naming Conventions` must appear before `## Development Conventions`.

- [ ] **Step 4: Commit**

```bash
git add CLAUDE.md
git commit -m "docs(claude-md): add naming conventions section"
```

---

### Task 2: Add Commit Conventions section

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Insert `## Commit Conventions` after `## Naming Conventions` and before `## Development Conventions`**

```markdown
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
```

- [ ] **Step 2: Verify section order**

Run:
```bash
grep "^## " CLAUDE.md
```

Expected order:
```
## Project Overview
## Repository Structure
## Backend (Java + Spring Boot)
## Frontend (React)
## Database (PostgreSQL)
## Docker Compose Services
## Naming Conventions
## Commit Conventions
## Development Conventions
## Running Locally
```

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "docs(claude-md): add commit conventions section"
```

---

### Task 3: Add Quality Standards section

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Insert `## Quality Standards` after `## Commit Conventions` and before `## Development Conventions`**

```markdown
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
- Test files in `__tests__/` adjacent to source, or `.test.{js,jsx}` suffix
```

- [ ] **Step 2: Verify section order**

Run:
```bash
grep "^## " CLAUDE.md
```

Expected order now includes `## Quality Standards` between `## Commit Conventions` and `## Development Conventions`.

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "docs(claude-md): add quality standards and test conventions section"
```

---

### Task 4: Add Definition of Done section

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Insert `## Definition of Done` after `## Quality Standards` and before `## Development Conventions`**

```markdown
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
```

- [ ] **Step 2: Verify final section order**

Run:
```bash
grep "^## " CLAUDE.md
```

Expected final output:
```
## Project Overview
## Repository Structure
## Backend (Java + Spring Boot)
## Frontend (React)
## Database (PostgreSQL)
## Docker Compose Services
## Naming Conventions
## Commit Conventions
## Quality Standards
## Definition of Done
## Development Conventions
## Running Locally
```

- [ ] **Step 3: Verify no broken markdown (unclosed fences or placeholder text)**

Run:
```bash
grep -n "TBD\|TODO\|FIXME\|placeholder" CLAUDE.md
```
Expected: no output.

- [ ] **Step 4: Commit**

```bash
git add CLAUDE.md
git commit -m "docs(claude-md): add definition of done section"
```
