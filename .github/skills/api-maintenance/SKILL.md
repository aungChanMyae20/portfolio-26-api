---
name: portfolio-api-maintenance
description: Maintain or improve this portfolio's Express, TypeScript, Prisma, PostgreSQL, routes, controllers, authentication, and migrations.
---

# Portfolio API maintenance

Use this workflow for API features, bug fixes, and backend refactoring.

1. Trace the relevant route, middleware, controller, Prisma model, and existing frontend consumer before editing. Keep route registration, authorization, validation, and persistence responsibilities clear.
2. Validate external input and use explicit response status codes and shapes. Keep admin operations protected by `authMiddleware`; never expose password hashes, secrets, or privileged data.
3. For a Prisma model change, update `prisma/schema.prisma`, generate the client, create/review a development migration, and update seed data only if the change requires it. Do not use `db:push` in production.
4. Keep credentials and signing/encryption keys in environment configuration. Verify production configuration does not rely on development defaults. Coordinate any frontend-visible contract or encryption changes using `api-contract-change`.
5. Validate with:

   ```sh
   npm run build
   ```

   For Prisma changes, also run `npm run db:generate` and inspect the migration. There is no test script configured currently; report any unavailable test coverage clearly.
