# Coaching Management Server

A TypeScript REST API for managing an academic institution — students, faculty, admins, academic structure, courses, and semester registration — built with Express, Mongoose, and Zod.

> Note: despite the repository name, the modules in this codebase model a university/college-style academic system (academic faculties, departments, semesters, offered courses).

## Overview

The server follows a modular architecture: every domain lives in its own module under `src/app/modules/` with its own routes, controller, service, model, interface, and Zod validation. Cross-cutting concerns — authentication, request validation, global error handling, and query building — sit in dedicated middleware, error, and builder layers.

## Features

- **Authentication & authorization** — JWT access + refresh tokens, bcrypt password hashing, cookie parsing, role-based `auth` middleware.

- **User management** — create and manage students, faculty, and admins through dedicated modules.

- **Academic structure** — academic faculties, academic departments, and academic semesters.

- **Courses** — course catalogue, offered courses, and semester registration modules.

- **Validation** — Zod schemas validated per-request through a `validateRequest` middleware.

- **Query building** — a reusable `QueryBuilder` for search, filter, sort, pagination, and field selection.

- **Error handling** — centralized global error handler with dedicated handlers for Zod, Mongoose validation, and cast errors.

- **Graceful shutdown** — process handlers for `unhandledRejection` and `uncaughtException`.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Language | TypeScript |
| Framework | Express 4 |
| Database | MongoDB via Mongoose 8 |
| Auth | JSON Web Tokens, bcrypt |
| Validation | Zod |
| Tooling | ts-node-dev, ESLint, Prettier |

## API Modules

All routes are mounted under `/api/v1`:

| Base path | Module |
| --- | --- |
| `/auth` | Login, refresh token, password flows |
| `/user` | User creation and management |
| `/students` | Student records |
| `/faculties` | Faculty records |
| `/academic-faculties` | Academic faculties |
| `/academic-departments` | Academic departments |
| `/academic-semisters` | Academic semesters |
| `/courses` | Courses |
| `/semister-ragistration` | Semester registration |

## Getting Started

### Prerequisites

- Node.js and npm

- A MongoDB database (local or Atlas)

### Installation

```bash
git clone https://github.com/aliashraftamim/Coaching-Management-Server.git
cd Coaching-Management-Server
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in your own values:

```env
NODE_ENV=development
PORT=5000
DATABASE_URL=mongodb+srv://<username>:<password>@<cluster>/<database>
DEFAULT_PASS=change-me
BYCRIPT_SALT_ROUND=12
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me
JWT_ACCESS_EXPIRE_IN=10d
JWT_REFRESH_EXPIRE_IN=365d
```

### Run

```bash
# Development (auto-restart)
npm run dev

# Production build + run
npm run build
npm run prod
```

The API listens on the configured `PORT`; `GET /` returns a health-check message. CORS is configured for a local frontend at `http://localhost:5173` with credentials enabled.

## Project Structure

```text
src/
├── app.ts                  # Express app, middleware, route mounting
├── server.ts               # DB connection, server bootstrap, shutdown handlers
└── app/
    ├── builder/            # Reusable QueryBuilder
    ├── config/             # Environment configuration
    ├── error/              # Zod / Mongoose / cast error handlers
    ├── interface/          # Shared error + Express type extensions
    ├── middleware/         # auth, validateRequest, globalErrorHandler, notFound
    ├── modules/            # Admin, Auth, academic*, course, faculty,
    │                       # offeredCourse, semisterRagistration, students, user
    ├── routes/             # Central route registry (/api/v1)
    └── utils/              # catchAsync and helpers
```

Each module follows the same pattern: `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.model.ts`, `*.interface.ts`, `*.validation.ts`.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Run with ts-node-dev (respawn, transpile-only) |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm run prod` | Run the compiled server |
| `npm run lint` / `lint:fix` | ESLint over `src/` |
| `npm run prettier:fix` | Format `src/` with Prettier |
