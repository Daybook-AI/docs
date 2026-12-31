# Phase 7 - Angular Insight Feature

## Implementation Summary

Added a complete standalone Angular Insight feature integrated with the existing authenticated HttpClient pipeline.

## Components

- Insight dashboard: [insights.ts](../daybook-frontend/src/app/features/insights/pages/insights/insights.ts)
- Reusable insight card: [insight-card.ts](../daybook-frontend/src/app/features/insights/components/insight-card/insight-card.ts)
- Insight detail: [insight-detail.ts](../daybook-frontend/src/app/features/insights/pages/insight-detail/insight-detail.ts)
- Insight history: [insight-history.ts](../daybook-frontend/src/app/features/insights/pages/insight-history/insight-history.ts)

The [Insight detail page](../daybook-frontend/src/app/features/insights/pages/insight-detail/insight-detail.html) shows confidence alongside the observation dates. It displays the API score as a whole percentage, including `0%` for zero. A `null` score appears as “Unavailable”.

## API Service

`InsightService` communicates with:

- `GET /api/insights`
- `GET /api/insights/:insightId`
- `GET /api/insights/:insightId/evidence`
- `GET /api/insights/history`

It uses environment-based `AppConstants.domain`, the existing credentialed auth interceptor, typed responses, and database-backed pagination.

## Models

The frontend interfaces match the backend:

- category union
- `ACTIVE`/`RESOLVED` status
- list item
- detail
- evidence
- pagination metadata
- paginated response

## Navigation

- `/insights` dashboard
- `/insights/history`
- `/insights/:id` detail
- supporting evidence links to `/journal/:journalId`

All routes remain protected by `authGuard`.

## UI States

Implemented loading, empty, error, retry, pagination, category/status filtering, and evidence states.

## Verification

- Angular production build passes.
- Added typed InsightService unit coverage for active, detail evidence, and history requests.
- Headless Angular test run passed; the suite reported 2 executed tests successful and 9 skipped.
