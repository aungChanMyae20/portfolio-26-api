---
name: portfolio-api-contract-change
description: Coordinate compatible changes to the contract between the separate portfolio frontend and Express API repositories.
---

# Portfolio API contract change

Use this workflow whenever a change affects an API route, HTTP method, request or response payload, status/error behavior, authentication, or the encrypted-payload protocol.

1. Keep the two repositories separate. Inspect the corresponding route/controller and frontend `apiClient` call/type; do not combine repositories, move code across their boundaries, or couple their package scripts.
2. Write down the intended request, response, status, and authentication behavior before editing. Check current consumers and preserve compatibility where practical.
3. Change the API implementation and frontend caller/types together when both repositories are available. If only one is checked out, make the local change safe and clearly identify the required counterpart change rather than silently assuming it exists.
4. Keep validation, authorization, and persistence on the API. Keep UI state and rendering on the frontend. Protect administrative endpoints with the existing authentication middleware.
5. Treat changes to encryption as a coordinated protocol migration: inspect both implementations, keep keys/configuration aligned, and never describe browser-held key material as a secret or security boundary.
6. Validate each repository independently:
   - Frontend: `npm run lint` and `npm run build`.
   - API: `npm run build`; for Prisma schema changes, generate the client and create/review a migration in development.
7. Update each repository's documentation when its setup or contract changes. State which repositories changed and which checks actually passed.
