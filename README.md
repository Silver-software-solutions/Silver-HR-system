# Silver HR System

HR system for Silver Book: employee records for a company spread over cities, branches and departments. Django REST Framework and PostgreSQL, with JWT authentication and WebSocket channels.

The application lives in [`backend/`](backend/README.md). That README has the full guide: tech stack, quick start for local development, running with Docker, API documentation, testing and the migration workflow.

## What it is

The company runs out of several cities, each with branches, and each branch with departments. The system holds employee records at that structure, plus the API the front end and the mobile app use.

## Access control

Access is scoped to city, branch or department: a user sees the records for their own scope, not the whole company. The scope is enforced on the queryset, so a list endpoint and a detail endpoint answer with the same rules.

## Tests

254 automated tests cover the models, the API and the access-control rules. See the Testing section of [`backend/README.md`](backend/README.md) for the command.

## How to run

See Quick Start in [`backend/README.md`](backend/README.md). You need Python 3.14 and PostgreSQL 17, or Docker and Docker Compose for the containerised setup.

## Branch naming

`feature/<short_description>`, `fix/<short_description>`, `docs/<short_description>`.
