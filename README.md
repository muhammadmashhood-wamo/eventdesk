# EventDesk

EventDesk is an event discovery and ticket booking application. The backend is a FastAPI service backed by PostgreSQL; the React frontend is a browser client for attendee, organizer, and admin workflows.

## Requirements

- Python 3.14 and [uv](https://docs.astral.sh/uv/)
- PostgreSQL
- Node.js 20.19+ or 22.12+

## Setup

### Run with Docker

Install Docker Engine with the Docker Compose plugin, or Docker Desktop if you prefer a graphical app. On Linux, follow the instructions for your distribution in the [Docker Engine installation guide](https://docs.docker.com/engine/install/); Docker Desktop for Linux is also available in its [installation guide](https://docs.docker.com/desktop/setup/install/linux/). You do not need to install Python, Node.js, or PostgreSQL on the host for this method. Docker downloads the required base images and application dependencies on the first build.

From the project root, copy the Docker environment template and set local credentials:

```sh
cp .env.example .env
openssl rand -hex 32
openssl rand -hex 16
```

Put the first generated value in `SECRET_KEY` and the second in `POSTGRES_PASSWORD` in `.env`. Hex values avoid URL-encoding issues in the database connection string. Keep `.env` private; it is excluded from the Docker build context and Git.

Build and start the application:

```sh
docker compose up --build
```

Compose starts PostgreSQL, waits for it to become healthy, runs the Alembic migrations, and then starts the API and frontend. Open:

- Frontend: `http://localhost:8080`
- API documentation: `http://localhost:8000/docs`
- Health check: `http://localhost:8080/health`

Stop the containers with `Ctrl+C`, or run `docker compose down` in another terminal. Database data is kept in a named Docker volume. To remove the containers and permanently delete that database volume, run `docker compose down -v`.

Check that Docker and Compose are installed with `docker --version` and `docker compose version`.

### Backend

Create a local environment file in `backend/` and update its database URL and secret key:

```sh
cd backend
cp .env.example .env
```

Install Python dependencies and apply database migrations:

```sh
uv sync --all-groups
uv run alembic upgrade head
```

Start the API:

```sh
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API documentation is available at `http://localhost:8000/docs`; the OpenAPI document is at `http://localhost:8000/api/v1/openapi.json`.

### Frontend

Start the React client in a second terminal:

```sh
cd frontend
npm ci
npm run dev
```

The frontend defaults to `http://localhost:8000/api/v1` and `ws://localhost:8000/api/v1`. Override these with `VITE_API_BASE_URL` and `VITE_WS_BASE_URL` in `frontend/.env.local` if needed.

## Tests and Checks

Run the backend test suite from `backend/`:

```sh
cd backend
uv run pytest -q
```

Run the frontend checks from `frontend/`:

```sh
cd frontend
npm run build
npm run lint
```

## Features

- Email/password registration and login, hashed passwords, JWT access/refresh tokens, and role-protected routes.
- Event creation and management, discovery filters, sorting, pagination, and organizer/admin stats.
- Ticket bookings for all roles with row-level locking to prevent overselling, plus cancellation and soft deletion.
- Display names, profile updates, admin user soft deletion, reviews, one-level replies, mentions, notifications, and audit logs.
- WebSocket ticket and notification updates, scheduled event reminders, and automatic event completion.

The data model diagram is in [event_desk_erd.png](event_desk_erd.png). The frontend endpoint map and known API limitations are documented in [frontend/ENDPOINT_COVERAGE.md](frontend/ENDPOINT_COVERAGE.md) and [frontend/BACKEND_GAPS.md](frontend/BACKEND_GAPS.md).

## Remaining Gaps Against the Requirements

- The API does not include event/entity identifiers in notification payloads, so the UI cannot always link a notification directly to its resource.
- There is no organizer-facing attendee list or export endpoint.
- Password reset, MFA, payments, seat selection, waiting lists, and recurring events are not implemented; these are optional bonuses in the brief.
