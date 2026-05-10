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

## Development Conventions

- REST: plural nouns for resources (`/tasks`, `/users`)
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
