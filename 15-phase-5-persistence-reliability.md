# Phase 5 - Persistence and Reliability

## Implementation Assessment

Phase 4 already supplied a validated action contract and a processor that wrote insights and completed generation runs. Phase 5 was implemented by separating persistence into `InsightLifecycleService`, hardening generation-run metadata, and moving duplicate and evidence operations into transaction boundaries.

## Services and Methods

### `InsightLifecycleService`

Central persistence service for validated AI decisions.

- processes `CREATE`, `UPDATE`, `RETAIN`, and `RESOLVE`;
- verifies generation-run worker identity and lease;
- verifies insight ownership;
- synchronizes evidence with server-side journal ownership checks;
- prevents exact logical duplicate creation;
- completes the run and advances the successful checkpoint only in the same transaction.

### `InsightDecisionProcessor`

Remains the Phase 4-to-persistence bridge. It delegates all database mutations to `InsightLifecycleService`.

### `InsightGenerationService`

Updated generation failure handling now distinguishes malformed/invalid output, records bounded retry metadata, and prevents stale workers from completing runs.

## Database Changes

### `Insight`

Added:

- `logicalKey String?`
- index on `(userId, status, logicalKey)`
- partial unique index for one active insight per `(userId, logicalKey)`

Migration:

- `20261216204500_add_phase5_persistence_reliability`

Existing insights receive a logical key derived from category and normalized title.

### `InsightGenerationRun`

Added:

- `attemptCount`
- `maxAttempts`
- `nextRetryAt`
- `failureKind` (`RETRYABLE` or `PERMANENT`)

## Persistence Flow

```text
Validated AI Decisions
  -> Verify PROCESSING run, worker ID, lease, and user
  -> Apply CREATE/UPDATE/RETAIN/RESOLVE
  -> Synchronize evidence
  -> Guard completed run and checkpoint monotonicity
  -> Complete run and successful-generation baseline
  -> Commit transaction atomically
```

AI calls remain outside all database transactions.

## Duplicate Detection

Application duplicate detection is deterministic:

- category plus normalized title;
- exact existing logical key;
- exact category plus case-insensitive title;
- active insights are preferred;
- resolved matches can be reactivated and updated instead of duplicating.

The database partial unique index prevents two active rows from sharing `(userId, logicalKey)`.

Limitations:

- it does not perform semantic similarity matching;
- genuinely similar but differently phrased insights can remain distinct;
- title changes update the logical key and may require later duplicate normalization.

## Evidence Synchronization

- CREATE: create evidence after server-side journal ownership validation.
- UPDATE: add current evidence, remove evidence outside the validated supporting set, and use `createMany({ skipDuplicates: true })`.
- RETAIN: make no database write.
- RESOLVE: preserve evidence.

Cross-user evidence and cross-user target insight writes are rejected.

## Run Tracking and Retry

Generation attempts record:

- attempt and maximum attempt count;
- retry time;
- failure kind;
- worker ID and lease;
- completion and duration;
- CREATE/UPDATE/RETAIN/RESOLVE counts;
- token usage and validation errors.

Retryable failures move a run to `RETRYING`, then the existing recovery path moves it to `PENDING` after `nextRetryAt`. Permanent failures move directly to `FAILED`. Invalid JSON and invalid response schema are not retried.

## Concurrency and Checkpoints

- only a claimed worker with matching worker ID and unexpired lease can persist;
- lifecycle writes use a short PostgreSQL serializable transaction;
- run completion uses conditional status and worker constraints;
- successful checkpoints only move forward;
- stale workers cannot complete or overwrite newer processing state.

## Verification

Passed:

- backend build;
- 15 focused lifecycle, eligibility, context, validation, and processor tests;
- Prisma migration generation and deployment;
- database migration status is current.

Remaining limitations:

- no database integration test environment is configured for live concurrent CREATE stress tests;
- no durable queue or scheduler is implemented;
- retries are triggered through existing eligibility/recovery checks rather than a separate worker scheduler;
- duplicate detection is deterministic rather than semantic;
- REST insight list or lifecycle APIs were not required for this persistence phase.
