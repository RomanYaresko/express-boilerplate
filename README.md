# Express.js REST API Boilerplate

A TypeScript-first Express.js boilerplate for building REST APIs with MVC architecture.

## Overview

This project is focused on clean API development with:

- Express.js for HTTP server and routing
- MVC architecture for separation of concerns
- Prisma as ORM and migration manager
- PostgreSQL database via Docker Compose
- TypeScript as the only language
- Nodemon for automatic restart during development
- bcryptjs for password hashing
- jsonwebtoken for authentication
- Zod for request/response schema validation
- CORS for cross-origin access control
- Helmet for secure HTTP headers
- Morgan for request logging
- Swagger (OpenAPI) for API documentation UI
- ESLint for linting
- Prettier for code formatting
- Path aliases where `@` maps to `/src`

## Tech Stack

- Runtime: Node.js
- Framework: Express.js
- Language: TypeScript
- ORM: Prisma
- Database: PostgreSQL
- Containerization (DB): Docker Compose
- Validation: Zod
- Security Headers: Helmet
- API Docs: Swagger UI

## Project Structure

```text
src/
  config/
  constants/
  controllers/
  docs/
  dtos/
  middlewares/
  routes/
  services/
  types/
  utils/
prisma/
bin/
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set environment variables

Create a `.env` file (you can use `.env.example` as a template).

Expected variables include:

- DATABASE_URL
- PORT
- SECRET_KEY
- JWT_EXPIRE_TIME
- JWT_ALGORITHM
- CORS_ALLOWED_ORIGINS (comma-separated list, use `*` to allow all)

### 3. Start PostgreSQL with Docker Compose

```bash
docker compose up -d
```

### 4. Run Prisma migrations

```bash
npm run prisma:migrate
```

### 5. Start development server

```bash
npm run dev
```

The API will run on the configured port, and Swagger UI is available at the root URL (`/`).

## NPM Scripts

- `npm run dev`: Start server in development with nodemon and ts-node
- `npm run build`: Compile TypeScript and resolve aliases in build output
- `npm run start`: Run compiled app from `dist`
- `npm run prisma:generate`: Generate Prisma client
- `npm run prisma:migrate`: Create/apply Prisma migrations
- `npm run prisma:studio`: Open Prisma Studio
- `npm run lint`: Run ESLint
- `npm run lint:fix`: Run ESLint with auto-fix
- `npm run format`: Run Prettier write mode
- `npm run format:check`: Run Prettier check mode

## Architecture

This boilerplate follows MVC-style layering:

- Routes: endpoint definitions
- Controllers: request/response handling
- Services: business logic and data access orchestration
- DTOs/Schemas: request/response validation and typing

## Authentication and Security

- Passwords are hashed using `bcryptjs`
- JWT tokens are issued and verified using `jsonwebtoken`
- Zod is used to validate DTOs and request payloads
- Helmet is used to set secure HTTP headers
- CORS is enabled for cross-origin access control

## Path Alias

TypeScript path alias is configured so:

- `@/*` -> `src/*`

Example:

```ts
import { userService } from "@/services/user.service";
```

## Future Improvements

- Add automated test implementation
- Add Passport.js for authentication functionality
- Add Express.js app service to Docker Compose to run API in a container

## Notes

- Prisma migrations are stored in `prisma/migrations`
- Generated Prisma client is under `src/generated/prisma`
