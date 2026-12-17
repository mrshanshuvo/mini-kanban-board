# Mini Kanban Board — Backend API

NestJS 12 + Prisma 5 + PostgreSQL REST API for the **Mini Kanban Board** application, providing JWT authentication, board-level RBAC (`OWNER`, `EDITOR`, `VIEWER`), column management, atomic drag-and-drop task reordering, and Swagger documentation.

## Technology Stack

- **Framework**: NestJS 12, TypeScript 6
- **Database & ORM**: PostgreSQL, Prisma 5 (`@prisma/client`)
- **Auth & Validation**: Passport JWT (`passport-jwt`), `bcrypt`, `class-validator`, `class-transformer`
- **API Docs**: `@nestjs/swagger` (mounted at `/api/docs`)
- **Testing & Tooling**: Vitest, Supertest, `oxlint`, Prettier

## Key Implementation Details

- **Global Prefix & Validation (`src/main.ts`)**: All routes are mounted under `/api` with global `ValidationPipe` (`whitelist: true`, `transform: true`, `forbidNonWhitelisted: true`).
- **Atomic Task Movement (`src/tasks/tasks.service.ts`)**: `TasksService.moveTask` runs inside `prisma.$transaction`, verifies `OWNER` or `EDITOR` role (rejecting `VIEWER` and cross-board moves), computes midpoint `order` values, and automatically rebalances column task positions in steps of `1000` when `Math.abs(nextOrder - prevOrder) < 0.001`.
- **Database Models (`prisma/schema.prisma`)**: `User`, `Board`, `BoardMember`, `Column`, and `Task` (`BoardRole`, `TaskPriority`).

## Environment Variables

Copy `.env.example` to `.env`:

| Variable | Description |
| --- | --- |
| `PORT` | HTTP server port (default `4000`) |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret for signing JWTs |

## Scripts

```bash
npm install
npx prisma generate
npx prisma migrate dev
npm run prisma:seed

npm run start:dev     # Watch mode
npm run build         # Compile to dist/
npm run start:prod    # Run production build
npm run lint          # Run oxlint on src/ and test/
npm test              # Run Vitest unit tests
npm run test:e2e      # Run E2E tests
```
