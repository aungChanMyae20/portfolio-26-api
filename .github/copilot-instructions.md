# Backend repository instructions

- This repository is the standalone Express 5, TypeScript, Prisma 7, and PostgreSQL API. Keep its package manifest, lockfile, Git history, and release lifecycle independent from the frontend repository.
- Keep HTTP routes in `src/routes/`, request handling in `src/controllers/`, shared middleware in `src/middleware/`, and persistence in Prisma. Do not move database logic into the frontend.
- Validate and constrain incoming data at the API boundary. Keep administrative routes protected by `authMiddleware`; never rely on frontend route guards for authorization.
- Treat Prisma schema and migrations as a coordinated unit. For schema changes, generate the Prisma client and create/review a development migration; never treat `db:push` as the production migration path.
- Coordinate route, payload, response, authentication, and encryption changes with the sibling frontend when available. Keep response shapes and status/error behavior compatible with actual frontend callers and types.
- Keep secrets in local/deployment environment configuration, not source control. Require strong, unique secrets outside development; do not rely on fallback/default secrets in production. Never expose database credentials or JWT signing secrets to the frontend.
- Do not silently swallow errors or return success-shaped fallbacks. Follow the established middleware and controller conventions while making failures observable and responses useful to clients.
- Make focused changes, preserve unrelated working-tree edits, and update directly relevant documentation.
- When this parent workspace is open in VS Code, its `.mcp.json` provides GitHub and Playwright MCP servers. Use GitHub tools for relevant repository/issue/PR context and Playwright only when browser-based verification is useful; get approval for consequential actions.

## Validation

- `npm run build`
- For Prisma changes, also run `npm run db:generate` and review the generated migration.

There is no configured test script at present. Do not claim tests were run unless test tooling is added and actually run.

For API-specific workflows, use `.github/skills/api-maintenance/SKILL.md`. For cross-repository contract work, use `.github/skills/api-contract-change/SKILL.md`.
