# AGENTS.md — BEST CRM Backend (`best-crm`)

## Overview

Backend API for **BEST CRM** (CRM system for BEST UrFU, deployed at `https://crm.urfubest.ru/api`).

This project uses a **polyrepo** layout:
- **Backend (this repo):** `https://github.com/S3V04KA/best-crm.git`
- **Frontend (separate repo):** `git@github.com:S3V04KA/best-crm-front.git`

The two repos are coupled via the generated OpenAPI spec ([openapi.json](./openapi.json)). Any API contract change here must be synced to the frontend repo.

## Tech Stack

- **Runtime / Framework:** Node.js 22, NestJS 11, TypeScript 5.7
- **Database / ORM:** PostgreSQL 16, TypeORM 0.3 (`pg`)
- **Auth:** Passport + JWT (`passport-jwt`), `bcrypt`
- **Validation / Docs:** `class-validator`, `class-transformer`, `@nestjs/swagger` (`swagger-ui-express`)
- **Email / Import:** `nodemailer` (SMTP), `csv-parser`
- **Testing / Tooling:** Jest, Supertest, ESLint 9, Prettier

## Architecture & Directory Layout

- `src/main.ts` — App bootstrap: global prefix `/api`, CORS (`origin: '*'`), global `ValidationPipe` (`whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`), Swagger UI at `/api/docs`, OpenAPI JSON export when `GENERATE_OPENAPI=true`.
- `src/app.module.ts` — Root module & TypeORM PostgreSQL configuration.
- `src/entities/` — TypeORM entities:
  - `user.entity.ts`, `role.entity.ts`, `permission.entity.ts`, `role-permission.entity.ts`, `user-permission-override.entity.ts`
  - `workspace.entity.ts`, `workspace-user-override.entity.ts`
  - `lead.entity.ts` (`LeadStatus`: `SEND_PS`, `RECALL`, `SIGN`, `CANCEL`; `CallType`: `FIRST`, `SIGN`, `SEND_PS`, `DONT_CALL`)
  - `company-type.entity.ts`
- `src/auth/` — Login/registration, JWT strategy & guards (`JwtAuthGuard`, `PermissionsGuard`, `WorkspaceGuard`), `@Permissions()` and `@ApiWorkspaceId()` decorators.
- `src/acl/` — RBAC & permission overrides (`PermissionCodes` in `src/acl/enums/permission-codes.ts`).
- `src/seed/` — Startup seeding for permissions and default roles (`admin`, `vp4cr`, `resp`, `member`).
- `src/workspace/` — Workspace CRUD, user membership/overrides, proposal (PS) templates and PDF uploads (stored in `./data/PS`).
- `src/leads/` — Leads CRUD, workspace-scoped routes (`/api/leads/:workspaceId/...`), status updates, CSV import (see [CSV_IMPORT_API.md](./CSV_IMPORT_API.md)), sending commercial proposals via SMTP.
- `src/company-type/` — Company type dictionary (`/api/company-types`).
- `src/users/` — User listing and `/api/users/me`.
- `src/mail/` — Nodemailer SMTP wrapper.

## Commands

```bash
# Install dependencies
npm install

# Development (watch mode)
npm run start:dev

# Production build & run
npm run build
npm run start:prod

# Regenerate openapi.json (requires built dist/)
npm run build && npm run openapi:gen

# Lint & format
npm run lint
npm run format

# Tests
npm test
npm run test:e2e
```

## Environment & Storage

See [example.env](./example.env) for all variables:
- App: `DOMAIN`, `NODE_ENV`, `PORT` (default `3000`), `JWT_SECRET`, `JWT_EXPIRES_IN`, `BCRYPT_SALT_ROUNDS`
- Postgres: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` (plus `POSTGRES_*` for compose)
- SMTP: `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_MAIL_USER`, `SMTP_MAIL_PASS`
- Persistent files: `./data` is mounted to `/app/data` in Docker (proposal PDFs live in `./data/PS/`).

## Deployment (`ssh homeserver`)

- **Live production stack** is deployed from `/home/best/best-crm-app/best-crm` (`docker-compose.yml` + `docker-compose.override.yml`) under user `best`.
  - `bestcrm_backend` → Traefik route `Host('crm.urfubest.ru') && PathPrefix('/api')` → port `3000`
  - `bestcrm_postgres` → `postgres:16-alpine`
  - `bestcrm_mailpit` → `axllent/mailpit` → Traefik route `Host('crm-mail.urfubest.ru')` → port `8025`
- Note: `~/docker/best-crm` under user `diamondcat` on `homeserver` is an older standalone copy, not the live Traefik-routed deployment.

## Conventions & Gotchas

1. **TypeORM `synchronize: true` is enabled** in `src/app.module.ts`. Be very careful when renaming or dropping columns/enums on entities — changes apply automatically on startup and can cause data loss in production.
2. **Strict DTO validation:** `ValidationPipe` has `forbidNonWhitelisted: true`. Any DTO field missing a `class-validator` decorator will be stripped or rejected with `400 Bad Request`.
3. **OpenAPI contract sync:** After changing controllers or DTOs, run `npm run build && npm run openapi:gen`, copy `openapi.json` to `best-crm-front/openapi.json`, and run `npm run generate:api` in the frontend repo.
4. **Lead creation requires a valid `companyTypeId`:** Although `CreateLeadDto.companyTypeId` is marked `@IsOptional()`, `LeadsWorkspaceController.create` and `LeadsService.create` currently enforce its presence and existence in `company_types` (which is not seeded by default).
5. **ACL / Guards order:** Workspace-scoped controllers use `@UseGuards(JwtAuthGuard, PermissionsGuard, WorkspaceGuard)` and `@Permissions(...)`. Keep `PermissionCodes` in sync with `best-crm-front/src/types/permissions.ts`.
