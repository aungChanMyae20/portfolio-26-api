# Portfolio API

This repository contains the Express 5, TypeScript, Prisma, and PostgreSQL API for the portfolio. Its React frontend is maintained separately in the sibling `portfolio-26` repository. The repositories have independent dependencies, Git histories, configuration, and releases; keep that separation.

## Local development

1. Copy `.env.example` to `.env` and configure `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, `ENCRYPTION_KEY`, and `CORS_ORIGIN`. Use local/development credentials and keep `.env` untracked.
2. Install dependencies and prepare the database:

   ```sh
   npm install
   npm run db:migrate
   ```

   `DIRECT_URL` is used by Prisma's migration configuration. Prisma Client is generated automatically before `npm run dev` and `npm run build`; you can also generate it explicitly with `npm run db:generate`. Seed development data only when needed with `npm run db:seed`.
3. Start the API:

   ```sh
   npm run dev
   ```

The API listens on port `4000` by default and exposes `GET /api/health`.

## Checks and database changes

```sh
npm run build
```

There is currently no API test script. Add focused tests for new behavior when test tooling is introduced. For Prisma schema changes, generate the client and create/review a migration in development; commit the schema and migration together. Do not use `prisma db push` as a production migration strategy.

## Frontend relationship

The frontend uses `http://localhost:4000/api` by default and sets its CORS origin to `http://localhost:5173`. Keep route, payload, response, auth, and encryption changes coordinated with the frontend's `src/api/client.ts` and `src/types/`. The API owns validation, authorization, persistence, and database schema.

See `.github/copilot-instructions.md` and `.github/skills/` for ongoing development guidance.
