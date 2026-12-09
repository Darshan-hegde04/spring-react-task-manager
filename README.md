# Task Manager (Spring Boot + React)

## 1) Overview

Full-stack task manager with a Spring Boot API (JWT auth + Flyway/Postgres) and a React + Vite frontend.

## 2) What it demonstrates

- JWT authentication (login/register) with a stateless Spring Security filter chain
- Full-stack workflow: teams + tasks CRUD, assignment, and status changes
- Database migrations via Flyway and a real Postgres database
- Local development with Maven + Vite against a local Postgres instance
- End-to-end smoke tests with Playwright

## 3) Quickstart (local)

### Prerequisites

- Java 17+
- Node.js 20+
- Maven Wrapper (`./mvnw` in `backend/`)
- PostgreSQL 16+ running locally

### Database

Create a database and user matching the defaults (or override via env / `.env`):

```sql
CREATE DATABASE taskmanager_db;
```

Default connection (see [backend/src/main/resources/application.properties](backend/src/main/resources/application.properties)):

- URL: `jdbc:postgresql://localhost:5432/taskmanager_db`
- Username / password: `postgres` / `postgres`

Optional env vars are documented in [.env.example](.env.example).

### Backend

```bash
cd backend
# optional: export SPRING_PROFILES_ACTIVE=dev
./mvnw -B spring-boot:run -Dspring-boot.run.profiles=dev
```

### Frontend

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Vite proxies `/api` to `VITE_PROXY_TARGET` (defaults to `http://localhost:8080`).

### URLs

- Frontend: http://localhost:5173
- Backend API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui/index.html
- OpenAPI JSON: http://localhost:8080/v3/api-docs

## 4) Demo (2 minutes)

1. Start Postgres, backend, and frontend using the Quickstart above.
2. Open the app at http://localhost:5173.
3. Login:
   - When running with the `dev` profile, the backend seeds demo users in [backend/src/main/java/com/taskmanager/api/config/DevDataSeeder.java](backend/src/main/java/com/taskmanager/api/config/DevDataSeeder.java).
   - Demo users (password is `password`): `alice`, `bob`, `charlie`, `dana`.
   - If you’re not running the `dev` profile, create an account via the UI at `/register`.
4. Click **Teams** → **New Team** → create a team.
5. From the new team card, click **View Tasks**, then create a task and change its status.
6. Optional: open Swagger UI and try the auth endpoints and task endpoints.

## 5) Tests

### Backend (JUnit)

```bash
cd backend
./mvnw -B test
```

Note: some Testcontainers-based integration tests are currently annotated with `@Disabled(...)` due to CI timing flakiness:
- [backend/src/test/java/com/taskmanager/api/AuthIntegrationTest.java](backend/src/test/java/com/taskmanager/api/AuthIntegrationTest.java)
- [backend/src/test/java/com/taskmanager/api/TeamTaskIntegrationTest.java](backend/src/test/java/com/taskmanager/api/TeamTaskIntegrationTest.java)
- [backend/src/test/java/com/taskmanager/api/TaskManagerApiApplicationTests.java](backend/src/test/java/com/taskmanager/api/TaskManagerApiApplicationTests.java)

### E2E (Playwright smoke)

Prereqs:
- Backend reachable at http://localhost:8080

```bash
cd frontend
npm ci
npm run e2e:install
npm run e2e
```

The smoke tests live in `frontend/e2e/smoke.spec.js` and cover:
- Login
- Create team → view tasks → create task → change status

Optional env vars:
- `E2E_USERNAME` / `E2E_PASSWORD` (defaults to `alice/password`)
- `PLAYWRIGHT_BASE_URL` (defaults to http://localhost:5173)

## 6) Project structure

- [backend/](backend/) — Spring Boot API
- [frontend/](frontend/) — React + Vite UI
- [frontend/e2e/](frontend/e2e/) — Playwright tests
- [backend/src/main/resources/db/migration/active/](backend/src/main/resources/db/migration/active/) — Flyway migrations

## 7) Troubleshooting

- Port conflicts:
	- Frontend uses `5173`
	- Backend uses `8080`
	- Postgres defaults to `5432`
- Reset the DB (re-runs migrations + dev seed on next start): drop and recreate `taskmanager_db`, then restart the backend with the `dev` profile.
