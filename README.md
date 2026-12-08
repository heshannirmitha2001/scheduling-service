# Scheduling Service

A NestJS backend for tutoring availability, one-on-one bookings, and group sessions with Zoom meeting provisioning.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

## Overview

Teachers publish availability and create group sessions. Students browse availability, reserve a slot, or enroll in a group session. The API stores schedules and attendance in PostgreSQL and provisions video meetings through Zoom when a session is created.

## Architecture

```mermaid
flowchart LR
    Client["Client or trusted upstream gateway"] --> Guard["Role guard and DTO validation"]
    Guard --> Availability["Availability module"]
    Guard --> Scheduling["Scheduling module"]
    Scheduling --> Availability
    Scheduling --> Zoom["Zoom adapter"]
    Availability --> ORM["TypeORM repositories"]
    Scheduling --> ORM
    ORM --> PG[("PostgreSQL")]
    Zoom -->|Server-to-Server OAuth and REST| API["Zoom API"]
```

| Module | Responsibility |
| --- | --- |
| Availability | Publish time slots, list a teacher's availability, and mark selected slots as booked. Slot records carry timing, booking state, and optional pricing. |
| Scheduling | Create scheduled sessions, record attendees, enforce enrollment rules, and return teacher or student views. |
| Zoom | Obtain an OAuth token, request meeting creation, and return meeting metadata to the scheduling service. |
| Auth and configuration | Authorize routes using role metadata, validate configuration with Joi, and validate incoming request DTOs. |

### Booking and enrollment

A one-on-one booking checks that its slot is available, marks it booked, provisions a Zoom meeting, then saves the session and its attendee. Group enrollment checks the session type, counts existing attendees against the configured capacity, and checks for an existing student enrollment. One-on-one booking returns the join URL. The session-list mapping includes host meeting details in both teacher and student views, so this response should be reviewed before deployment.

These checks occur as separate operations. A Zoom failure after a slot is marked booked can leave that slot reserved, and concurrent enrollment can race the capacity check. Paid group enrollment returns a mock payment session ID.

## Database design

```mermaid
erDiagram
    SCHEDULED_SESSIONS ||--o{ SESSION_ATTENDEES : records
    TEACHER_AVAILABILITY o|--o{ BOOKINGS : references
    BOOKINGS ||--o{ BOOKING_GROUP_SESSIONS : links
    GROUP_SESSIONS ||--o{ BOOKING_GROUP_SESSIONS : links
```

The active scheduling flow uses `teacher_availability`, `scheduled_sessions`, and `session_attendees`. The entity directory also defines `bookings`, `group_sessions`, and their many-to-many join table. Availability and session records use PostgreSQL `timestamptz` for time boundaries. Teacher and student identifiers refer to external identities.

## HTTP API

Protected routes use `x-user-id` and `x-user-role`. Role values are case-sensitive. The guard trusts these headers, so an upstream authentication layer must control them in a shared deployment.

| Method | Endpoint | Purpose | Access |
| --- | --- | --- | --- |
| GET | `/` | Service greeting | Public |
| GET | `/health/live` | Process liveness | Public |
| POST | `/scheduling/availability` | Publish teacher availability | Teacher |
| GET | `/scheduling/teachers/:teacherId/availability` | Browse a teacher's availability | Teacher or Student |
| POST | `/scheduling/group-sessions` | Create a group session and meeting | Teacher |
| GET | `/scheduling/group-sessions` | Browse group sessions | Teacher or Student |
| POST | `/scheduling/book-session` | Book a one-on-one slot | Student |
| POST | `/scheduling/enroll-group-session` | Enroll in a group session | Student |
| GET | `/scheduling/me/sessions` | List sessions for the requesting identity | Teacher or Student |

## Getting started

Use Node.js 20, pnpm, and PostgreSQL. Docker Compose can supply PostgreSQL 16. Meeting-creation flows also require a Zoom Server-to-Server OAuth app.

```sh
docker compose up -d db
pnpm install --frozen-lockfile
pnpm start:dev
```

Set the following in a root `.env` before starting Node. TypeORM synchronizes entity definitions outside production. For a production-mode run, provision the schema separately.

| Variables | Configuration |
| --- | --- |
| `NODE_ENV`, `PORT` | Use development for local schema synchronization. The API defaults to `3004`. |
| `DATABASE_URL` | PostgreSQL URI. Use the host's port `5433` for the Compose database. |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | Alternative to `DATABASE_URL`. Match the database instance. |
| `ZOOM_ACCOUNT_ID`, `ZOOM_CLIENT_ID`, `ZOOM_CLIENT_SECRET` | Zoom credentials for meeting creation. |

Use `docker compose up --build` to run the bundled app and database containers. The bundled app uses development settings and does not forward Zoom credentials. For meeting creation, run the host setup above or supply the three variables to the app container. Probe the service with `curl http://localhost:3004/health/live`.

```sh
pnpm build
pnpm test
pnpm test:e2e
```

Jest and Supertest provide application smoke tests. See the [API testing guide](API_TESTING_GUIDE.md) and [Zoom testing guide](API_TESTING_ZOOM.md) for manual workflows. The [image workflow](.github/workflows/deploy-to-aws-ecr.yaml) builds and publishes the Docker image to Amazon ECR.

## Repository map

```text
src/
  auth/          Header-based role checks
  availability/  Teacher slot management
  config/        TypeORM connection configuration
  entities/      PostgreSQL entity mappings
  health/        Liveness endpoint
  scheduling/    Session, booking, and enrollment flows
  zoom/          Zoom OAuth and meeting API adapter
test/            HTTP smoke tests
```

## Status

The scheduling and Zoom flows are implemented. Payment remains a mock flow. Authentication is delegated to callers that supply trusted identity headers.

The package declares `UNLICENSED`. The underlying [NestJS framework is MIT-licensed](https://github.com/nestjs/nest/blob/master/LICENSE).
