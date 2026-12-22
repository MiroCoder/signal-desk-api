# SignalDesk API

[![CI](https://github.com/MiroCoder/signal-desk-api/actions/workflows/ci.yml/badge.svg)](https://github.com/MiroCoder/signal-desk-api/actions/workflows/ci.yml)

A backend service for project-based ticket management, with authenticated access, relational persistence and explicit ticket lifecycle rules.

## Features

- JWT bearer authentication and Argon2 password hashing
- Owner-scoped projects and tickets; access to another user's records is rejected
- Ticket creation, updates, deletion, priority filtering and pagination
- Status workflow: open → in_progress → done, with invalid transitions rejected
- PostgreSQL constraints, indexes and Alembic migrations
- OpenAPI documentation and automated API tests

## Stack

Python · FastAPI · SQLAlchemy 2 · PostgreSQL · Psycopg 3 · Alembic · Pydantic · PyJWT · pwdlib · pytest · HTTPX · GitHub Actions

## Architecture

Request → FastAPI router → authentication / business rules → SQLAlchemy session → PostgreSQL.

`app/routers/` contains auth, project and ticket endpoints; `app/services/` contains ticket lifecycle rules, and `app/repositories/` contains ownership-aware ticket queries. Models and schemas define persistence and API contracts.

## Local setup

Python 3.12 and PostgreSQL are required. Create the local databases using an administrator connection:

```sql
CREATE USER signaldesk_user WITH PASSWORD 'local-password';
CREATE DATABASE signaldesk OWNER signaldesk_user;
CREATE DATABASE signaldesk_test OWNER signaldesk_user;
```

```bash
git clone https://github.com/MiroCoder/signal-desk-api.git
cd signal-desk-api
python -m venv .venv
# Activate .venv (Windows: .venv\Scripts\Activate.ps1)
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env`, set the database password and generate a random JWT secret with `python -c "import secrets; print(secrets.token_hex(32))"`.

```bash
python -m alembic upgrade head
python -m uvicorn app.main:app --reload
```

Open [Swagger UI](http://127.0.0.1:8000/docs). Register at `POST /register`, obtain a bearer token at `POST /login` and authorize requests to projects and tickets.

## API overview

| Endpoint | Methods |
| --- | --- |
| /health | GET |
| /register, /login | POST |
| /projects | GET, POST |
| /projects/{id} | GET, PATCH |
| /tickets | GET, POST |
| /tickets/{id} | GET, PATCH, DELETE |
| /tickets/{id}/status | PATCH |

## Verification

```bash
python -m pytest -q
```

Tests recreate tables in the dedicated `signaldesk_test` database; do not put valuable data there. CI runs migrations on a fresh PostgreSQL service, executes the tests and exercises the migrated API.

This is a portfolio backend, not a hosted production service.
