# Phase 6 - Backend Insight APIs

## Implementation Summary

Added a dedicated `InsightsModule` with:

- `InsightsController`
- `InsightQueryService`
- insight pagination/query DTOs
- response interfaces
- user-scoped Prisma queries

No database schema changes were required.

## Endpoints

### `GET /api/insights`

Returns active insights for the authenticated user.

Query parameters:

- `page` positive integer, default `1`
- `limit` positive integer, maximum `50`, default `20`
- `category` optional valid `InsightCategory`

Sorting:

- `lastObservedAt` descending
- `createdAt` descending
- `id` descending

### `GET /api/insights/history`

Returns resolved insights by default.

Query parameters:

- `page`
- `limit`
- `category`
- `status` optional valid `InsightStatus`

Sorting:

- `resolvedAt` descending
- `lastObservedAt` descending
- `createdAt` descending
- `id` descending

### `GET /api/insights/:insightId`

Returns insight details and evidence count. A missing or cross-user insight returns `404`.

### `GET /api/insights/:insightId/evidence`

Returns paginated evidence for the insight.

Response fields:

- evidence relationship ID
- journal ID
- journal title
- bounded 500-character text excerpt
- journal creation date

For each insight in the active list, history, and detail view, `evidenceCount` counts only linked journals that belong to the authenticated user and have not been soft-deleted. It matches the evidence endpoint’s `meta.total` across all pages for the same data. If every supporting journal is deleted, the insight remains visible with a count of zero and an empty evidence list.

## Pagination

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0,
    "hasNextPage": false,
    "hasPreviousPage": false
  }
}
```

## Security

All endpoints use the existing global `AccessTokenGuard`. Ownership is enforced in every Prisma `where` clause:

- insight queries include `userId`;
- detail lookup combines `id` and `userId`;
- evidence checks both insight ownership and journal ownership;
- no user ID is accepted from query or body parameters.

Invalid route IDs are validated by `ParseIntPipe`.

## Performance

- database-level count and pagination;
- stable deterministic sorting;
- selected response fields only;
- one evidence query plus one count query;
- no full journal content in list responses;
- evidence excerpts extracted from journal JSON and truncated in application code.

## Verification

- TypeScript build passed.
- Prisma schema validation passed.
- Prisma migration status is current.
- 17 focused insight/API/lifecycle tests passed.
- Targeted ESLint initially found an existing invalid Prettier `endOfLine: "any"` setting, which was corrected to `auto`; targeted lint was rerun afterward.
- Targeted lint completed with 0 errors and 4 test-only unsafe-argument warnings from mocked `PrismaService` casts.
