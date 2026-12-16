# Phase 3 - Insight Generation Eligibility Implementation Plan

## Status and assumptions

- This document is an implementation plan only. It does not modify application code.
- Recommended threshold values are initial product defaults, not scientifically validated values.
- The first implementation should use PostgreSQL transactions and database constraints for concurrency protection.
- Redis is not required for generation locking.
- User timezone support is not present in the current schema. Time calculations should use UTC until a timezone preference is added.
- Existing aggregation is not insight generation. It should remain separate from AI insight-generation eligibility and execution.

## 1. Existing architecture assessment

### Existing models

- `User`: owns journals, insight context, insights, and generation runs.
- `Journal`: stores journal content and soft-deletion state.
- `EntryAnalysis`: stores AI analysis results and has a unique `(journalId, contentHash)` constraint.
- `UserInsightContext`: stores aggregation context, pending count, totals, aggregation checkpoint, aggregation version, and `lastGeneratedAt`.
- `InsightGenerationRun`: stores generation-run lifecycle and token/cost data.
- `Insight` and `InsightEvidence`: represent generated insights and their supporting journals.

The relevant Prisma definitions are in [schema.prisma](../daybook-backend/prisma/schema.prisma).

### Existing implementation

- `EntryAnalysisService` creates a journal analysis, increments pending entries, and starts `maybeAggregate()` in the background.
- `InsightAggregationService` currently decides whether to aggregate by using `pendingEntries` and `lastGeneratedAt`.
- `updateAggregation()` advances `lastGenerationCheckpoint`, removes pending entries, increments `lastAggregatedVersion`, and updates `lastGeneratedAt`.
- `JournalService.updateJournalEntry()` and `removeJournalEntry()` invalidate journal analyses and force aggregation recalculation.
- `UserInsightContextRepository.invalidateJournalAnalyses()` removes analyses and adjusts pending and total counts.
- `InsightGenerationRun` exists in the schema but has no generation or eligibility service implementation.
- No scheduler or queue implementation is present.
- Redis exists globally but is not used for locking in the current insight flow.

The main implementation files are:

- [entry-analysis.service.ts](../daybook-backend/src/modules/entry-analysis/services/implementations/entry-analysis.service.ts)
- [insight-aggregation.service.ts](../daybook-backend/src/infra/insight-aggregation/insight-aggregation.service.ts)
- [user-insight-context.repository.ts](../daybook-backend/src/core/repositories/implementation/user-insight-context.repository.ts)
- [journal.service.ts](../daybook-backend/src/modules/journal/services/implementations/journal.service.ts)

## 2. Current implementation gaps

1. Aggregation and insight-generation eligibility are not modeled separately.
2. `lastGeneratedAt` is currently updated by aggregation, not by successful insight generation.
3. `lastGenerationCheckpoint` tracks aggregation progress, not a last-successful-generation baseline.
4. Eligibility thresholds are hardcoded in `InsightAggregationService`.
5. A failed generation has no safe representation in the current eligibility baseline.
6. No service reserves a generation slot atomically.
7. No lease or stuck-run recovery mechanism exists.
8. Concurrent requests can reach the generation workflow without database-level protection.
9. No run-to-insight relationship is modeled.
10. Journal updates and deletions do not invalidate the last successful insight baseline.

## 3. Critical architecture decisions

### Use the last successful generation as the baseline

Only a run with `status = COMPLETED` may advance the eligibility baseline.

The baseline must include:

- the completed run's `completedAt`; and
- the completed run's `outputCheckpoint`.

The baseline must not use:

- `PENDING`, `PROCESSING`, `FAILED`, or `RETRYING` runs;
- `lastAggregatedAt`;
- the last analysis or aggregation checkpoint;
- the last attempted generation.

### Separate eligibility from generation reservation

`InsightMilestoneService.evaluateEligibility()` must be read-oriented and deterministic. It must not create a run or call the AI provider.

`InsightMilestoneService.reserveGeneration()` must perform an atomic database operation. It must:

1. recover expired runs;
2. reject or report an active run;
3. atomically insert or claim one PENDING run;
4. return the reservation or `NOT_ELIGIBLE`/`ALREADY_ACTIVE`.

The AI insight-generation worker must then claim and process the reserved run. Eligibility and reservation must never be combined in an application-only check.

## 4. Recommended Prisma data model changes

### `UserInsightContext`

Add fields that make successful generation explicit and efficient:

| Field | Type | Required | Default | Purpose |
|---|---|---:|---:|---|
| `lastAggregatedAt` | `DateTime?` | No | none | Replaces the ambiguous use of `lastGeneratedAt` for aggregation |
| `lastAggregatedCheckpoint` | `Int` | Yes | `0` | Highest checkpoint processed by aggregation |
| `lastSuccessfulGenerationAt` | `DateTime?` | No | none | Baseline for elapsed-time and subsequent eligibility checks |
| `lastSuccessfulGenerationCheckpoint` | `Int` | Yes | `0` | Highest successfully generated analysis checkpoint |

Preserve `pendingEntries`, `totalAnalyzedEntries`, and `lastAggregatedVersion`.

Migration recommendation:

- Copy `lastGeneratedAt` to `lastAggregatedAt`.
- Copy `lastGenerationCheckpoint` to `lastAggregatedCheckpoint`.
- Do not initialize successful-generation fields from aggregation data.
- If existing `COMPLETED` generation runs exist, backfill `lastSuccessfulGenerationAt` and `lastSuccessfulGenerationCheckpoint` from the latest completed run.
- If no completed run exists, initialize successful-generation fields to null and zero.

### `InsightGenerationRun`

Add:

| Field | Type | Required | Default | Purpose |
|---|---|---:|---:|---|
| `leaseExpiresAt` | `DateTime?` | No | none | Detect crashed or stuck workers |
| `workerId` | `String?` | No | none | Identify the instance processing the run |
| `idempotencyKey` | `String?` | No | none | Allow safe reservation retries; unique |
| `modelUsed` | `String?` | No | none | Keep reservation independent of provider/model selection |

Index requirements:

- retain `(userId, createdAt)` and `(userId, status)`;
- add `@@index([leaseExpiresAt])`;
- add `@@unique([idempotencyKey])` when a key is present.

Add this partial PostgreSQL unique index in the migration because Prisma schema support for partial indexes is not needed by the application:

```sql
CREATE UNIQUE INDEX "InsightGenerationRun_one_active_per_user"
ON "InsightGenerationRun" ("userId")
WHERE "status" IN ('PENDING', 'PROCESSING', 'RETRYING');
```

The migration must use the actual enum values and current table name.

`idempotencyKey` should not use the same key across independent future runs. A recommended key format is:

```text
insight:<userId>:<inputCheckpoint>:<triggerReason>
```

It may be omitted for the first implementation if event-level checkpoint uniqueness and the partial active-run index provide sufficient protection.

### `Insight`

Add:

| Field | Type | Required | Default | Purpose |
|---|---|---:|---:|---|
| `generationRunId` | `Int?` | No | none | Trace generated insights back to a run |

Add a relation to `InsightGenerationRun` and an index on `generationRunId`. This is optional for eligibility but useful for idempotency and auditability.

This field should not make a run unique: one run can generate multiple insight rows.

## 5. Centralized configuration

Add configuration at `src/core/config/insight-generation.config.ts` or an existing configuration module.

Recommended initial defaults:

| Threshold | Initial default | Why |
|---|---:|---|
| Minimum initial entries | 10 | Enough to avoid an immediate, shallow first insight |
| Minimum initial journaling duration | 7 days | Allows a meaningful time window |
| Minimum initial distinct journaling days | 3 | Avoids crediting one-day bursts as sustained journaling |
| Minimum subsequent new entries | 10 | Preserve meaningful context over noise |
| Minimum subsequent distinct days | 3 | Require spread across several days |
| Minimum time between successful generations | 7 days | Avoid repeated generations for minor updates |
| Meaningful context change | 20% weighted change or at least 2 new themes | Require deterministic evidence of change |
| Generation lease duration | 15 minutes | Allows the worker to complete normal generation |
| Stuck-run recovery delay | 30 minutes | Leaves room for clock skew and lease extension |

All values should be environment-configurable where practical. Keep the meaningful-change algorithm fixed unless a configuration-driven threshold is required.

## 6. `InsightMilestoneService`

Place the service in `src/infra/insight-aggregation/` initially because it shares aggregation data and the existing repository module. A future dedicated `src/infra/insight-milestone/` module may be used once insight generation grows.

### Public interfaces

```ts
export type InsightEligibilityStatus =
    | 'ELIGIBLE'
    | 'NOT_INITIALIZED'
    | 'NOT_ELIGIBLE'
    | 'ALREADY_ACTIVE';

export interface InsightEligibilitySnapshot {
    isInitialGeneration: boolean;
    latestSuccessfulGenerationAt: Date | null;
    latestSuccessfulGenerationCheckpoint: number;
    newEntryCount: number;
    newAnalysisCount: number;
    distinctJournalingDays: number;
    elapsedJournalingDays: number;
    earliestJournalAt: Date | null;
    meaningfulContextChanged: boolean;
    contextChangeScore: number;
}

export interface InsightEligibilityResult {
    status: InsightEligibilityStatus;
    eligible: boolean;
    reasonCode:
        | 'INITIAL_THRESHOLD_MET'
        | 'SUBSEQUENT_THRESHOLD_MET'
        | 'INITIAL_ENTRIES_INSUFFICIENT'
        | 'INITIAL_DURATION_INSUFFICIENT'
        | 'INITIAL_DISTINCT_DAYS_INSUFFICIENT'
        | 'NEW_ENTRIES_INSUFFICIENT'
        | 'MINIMUM_INTERVAL_NOT_MET'
        | 'DISTINCT_DAYS_INSUFFICIENT'
        | 'NO_MEANINGFUL_CONTEXT_CHANGE'
        | 'NO_ANALYSES_AVAILABLE'
        | 'GENERATION_ALREADY_ACTIVE';
    snapshot: InsightEligibilitySnapshot;
}

export interface InsightGenerationReservation {
    reserved: boolean;
    runId: number | null;
    reasonCode:
        | 'RESERVED'
        | 'ALREADY_ACTIVE'
        | 'NOT_ELIGIBLE';
}

export interface InsightMilestoneService {
    evaluateEligibility(
        userId: number,
        triggerReason: string,
    ): Promise<InsightEligibilityResult>;

    reserveGeneration(
        userId: number,
        eligibility: InsightEligibilityResult,
        triggerReason: string,
        workerId?: string,
    ): Promise<InsightGenerationReservation>;

    recoverExpiredRuns(
        cutoff: Date,
    ): Promise<number>;
}
```

The exact interface may use existing Nest injection conventions, but names and responsibility boundaries should remain these.

### Internal responsibilities

- load or create `UserInsightContext`;
- read only the latest run with `status = COMPLETED`;
- recover expired runs before active-run checks;
- query first, last, and distinct journal activity deterministically;
- query unprocessed `EntryAnalysis` records after the successful-generation checkpoint;
- compare current and previous 30-day analysis periods;
- determine a context-change score without calling an AI model;
- return a structured result;
- reserve a PENDING run in a PostgreSQL transaction.

### Internal helper methods

- `loadBaseline(userId)`
- `calculateElapsedJournalingDays(userId)`
- `calculateDistinctJournalingDays(userId, since?)`
- `countNewEntries(userId, baselineCheckpoint)`
- `getAvailableAnalyses(userId, baselineCheckpoint)`
- `extractMeaningfulPatterns(analyses)`
- `calculateContextChangeScore(current, previous)`
- `evaluateInitialEligibility(snapshot)`
- `evaluateSubsequentEligibility(snapshot)`
- `recoverExpiredRunStatus(cutoff)`
- `createGenerationReservation(...)`

## 7. Initial-generation eligibility

Initial generation is eligible only if all of the following are true:

1. No `COMPLETED` generation run exists.
2. At least 10 successfully analyzed journal entries exist.
3. At least 3 distinct journaling days are represented.
4. The earliest active journal entry is at least 7 elapsed days old.
5. At least one meaningful theme or emotional pattern exists.
6. No active PENDING/PROCESSING/RETRYING run exists.

The entry count should count distinct journals with available analyses, not array occurrences in an analysis.

Context quality should require:

- at least 2 distinct themes or tones;
- at least 5 journal analyses for a fallback if themes are sparse; or
- an analysis summary plus an emotional tone.

These are product defaults and should be represented in configuration rather than scattered in code.

## 8. Subsequent-generation eligibility

Subsequent eligibility requires all of the following:

1. A latest successful run exists.
2. At least 7 days have elapsed since `completedAt`.
3. At least 10 journal entries or analyses are available after the successful run's output checkpoint.
4. At least 3 distinct journaling days are in the new period.
5. The deterministic context-change score meets the configured threshold.
6. No active generation run exists.

The main context-change score should compare:

- newly emerging themes;
- theme-frequency differences;
- emotional-tone differences;
- recurring suggested actions or behaviors;
- changes in themes already present in previous insights.

An initial deterministic score can be:

- 40% new-theme change;
- 30% theme-frequency change;
- 20% emotional-tone change;
- 10% recurring-action change.

Recommended thresholds should remain testable constants/configuration:

- at least 2 newly emerging themes; or
- weighted score >= 0.20.

Semantic AI comparison should not be used for basic eligibility. It may be used later for an optional, separately triggered insight-quality pass after successful deterministic eligibility.

## 9. Meaningful baseline calculations

Use database-derived data.

### Entry count since success

Count non-deleted journals that have at least one `EntryAnalysis` with `id > lastSuccessfulGenerationCheckpoint`.

If an entry was updated, the invalidation workflow deletes the old analysis and creates a new analysis with a higher ID. It therefore counts as new work.

If an entry is deleted or archived:

- exclude it from eligible analysis data;
- record deleted journals separately for future context comparison;
- do not count it as a newly created pending entry.

A deletion may lower the context-change score but can still justify recalculation. It should not automatically allow insight generation without a meaningful context change.

### Journaling duration

Track three separate values:

- elapsed journaling duration: now minus earliest active journal `createdAt`;
- distinct journaling days: count of distinct UTC or user-local date buckets;
- entry count: count of distinct journal records or valid analyses.

Multiple entries on one day count toward entry count but only once toward distinct days.

Until timezone data exists, all distinct-day calculations use UTC.

## 10. Eligibility evaluation flow

```text
1. Receive evaluation request.
2. Identify user.
3. recoverExpiredRuns(now - recovery cutoff).
4. Load latest COMPLETED generation run.
5. Load active PENDING/PROCESSING/RETRYING run.
6. If an active run exists, return ALREADY_ACTIVE.
7. Load user insight context and aggregation data.
8. If no COMPLETED run exists:
   evaluate initial thresholds.
9. Else:
   evaluate elapsed time;
   count entries after outputCheckpoint;
   count distinct days;
   compare current and previous analysis patterns.
10. Return eligibility snapshot and reason.
11. If eligible, separately call reserveGeneration().
12. Return reservation result and run ID.
13. The generation worker claims and executes the reserved run.
```

Evaluation must not create or mutate a generation run.

## 11. Atomic reservation and concurrency

### Reservation transaction

Inside one PostgreSQL transaction:

1. lock or upsert `UserInsightContext` using `FOR UPDATE`;
2. recheck active runs;
3. recheck that no completed baseline changed since eligibility evaluation;
4. calculate or pass the input checkpoint;
5. insert a PENDING run with `leaseExpiresAt = null`, `workerId = null`, and configured model;
6. commit.

The partial unique index is a second line of defense. An index violation means `ALREADY_ACTIVE`.

If Prisma's interactive transaction and raw locking are used, run all operations in one transaction rather than calling repository methods that start independent transactions.

### Claim by worker

The worker may claim PENDING by:

```text
UPDATE run
SET status = PROCESSING,
    startedAt = now,
    leaseExpiresAt = now + leaseDuration,
    workerId = instanceId,
    updatedAt = now
WHERE id = runId
  AND status = PENDING
  AND userId = userId
```

Only one worker can transition to PROCESSING.

### Success transaction

Only a worker with a matching run ID and PROCESSING status may complete it:

1. validate run status and worker/lease;
2. create or update insights and evidence;
3. set run status to COMPLETED;
4. set outputCheckpoint and completedAt;
5. set `lastSuccessfulGenerationAt` and `lastSuccessfulGenerationCheckpoint`;
6. commit all changes together.

This ensures a failed AI call or failed database transaction does not advance the successful baseline.

### Failure

On AI or processing failure:

1. set run status to FAILED;
2. set `errorMessage`;
3. set `completedAt`;
4. do not modify successful-generation fields;
5. preserve token/cost data if available.

A later eligibility request may reserve a new run. It must use the last completed baseline.

### Stuck run recovery

Every reservation and background sweep should mark expired PROCESSING/PENDING runs.

Recovery rule:

- if `leaseExpiresAt < now` for PROCESSING, set status to FAILED or RETRYING and store an expiration error;
- if PENDING has been idle beyond the stuck threshold, set FAILED or RETRYING;
- if there is a retry policy, start a new PENDING run with a distinct idempotency key.

The sweep must use a database update and status predicate to avoid accidentally recovering an already completed run.

## 12. Integration with existing services

### EntryAnalysis completion

After `EntryAnalysisService` successfully saves an analysis:

1. increment `pendingEntries`;
2. refresh or aggregate context through the existing aggregation service;
3. call `maybeEvaluateAndReserve()` asynchronously or trigger a small internal worker;
4. do not call AI insight generation directly from eligibility evaluation.

The existing background call to `maybeAggregate()` may remain, but it should not advance successful generation state.

### Journal creation

Journal creation alone should not start insight generation. It can increment available entry state only after analysis succeeds.

### Journal update

Continue invalidating the entry analysis and recalculating aggregation. Updated analyses receive a new analysis ID and should be available to future eligibility evaluation.

### Journal deletion

Continue soft deletion and analysis invalidation. The milestone service must exclude soft-deleted journals and detect an archived journal as context change where meaningful.

### Module ownership

Add `InsightMilestoneService` to `InsightAggregationModule` and export only its interface token.

New dependencies:

- `USER_INSIGHT_CONTEXT_REPOSITORY`
- `PrismaService`
- insight-generation configuration
- future insight generation worker/repository

Do not require Redis.

No public API endpoint is required for Phase 3. Internal entry-analysis and journal workflows are sufficient.

## 13. Prisma repository additions

Extend `IUserInsightContextRepository` with:

```ts
reserveGeneration(
    userId: number,
    inputCheckpoint: number,
    triggerReason: string,
): Promise<InsightGenerationReservation>;

findLatestCompletedGeneration(
    userId: number,
): Promise<InsightGenerationRun | null>;

findActiveGeneration(
    userId: number,
): Promise<InsightGenerationRun | null>;

countDistinctJournalingDays(
    userId: number,
    since?: Date,
): Promise<number>;

countNewAnalyses(
    userId: number,
    checkpoint: number,
): Promise<number>;

recoverExpiredRuns(
    cutoff: Date,
): Promise<number>;
```

Keep eligibility data querying in repository methods or a dedicated milestone repository rather than embedding SQL in the Nest service.

## 14. Query and transaction strategy

Use indexed queries:

- `Journal(userId, isDeleted, createdAt)`
- `EntryAnalysis(id)` and `(journalId, contentHash)`
- completed generation by `(userId, status, completedAt desc)`
- active generation by `(userId, status)`

Avoid loading full journal content into eligibility checks. Use only IDs, dates, themes, tones, actions, and analysis IDs.

Avoid repeated full-history scans:

- initial: aggregate once per eligibility request;
- subsequent: select `EntryAnalysis.id > outputCheckpoint`;
- context change: limit comparisons to configured rolling periods.

Keep interactive database transactions short:

- reservation: row lock plus run insert;
- completion: insight writes plus run/context update;
- no AI provider call inside a database transaction.

## 15. Testing plan

### Unit tests

- initial threshold met
- insufficient initial entries
- insufficient initial duration
- insufficient distinct days
- unavailable/empty analyses
- existing completed run
- insufficient new entries
- minimum interval not met
- meaningful change met
- no meaningful change
- multiple entries on one day
- non-consecutive journaling
- UTC distinct-day calculation
- soft-deleted or archived entries excluded
- failed run does not advance baseline
- latest completed run is selected instead of latest attempted run
- reservation is not performed by evaluation

### Repository/integration tests

- latest completed baseline
- latest failed run ignored
- first completed generation updates both successful fields
- aggregation does not advance successful fields
- concurrent eligibility/reservation requests
- partial unique index prevents duplicate active runs
- transaction rollback after AI failure
- run claim by only one worker
- run completion is atomic
- orphaned PENDING run recovery
- expired PROCESSING run recovery
- journal update creates a new analysis checkpoint
- journal deletion excludes it from context counts
- retry does not duplicate completed insights

### Concurrency tests

Use `Promise.all` from multiple Jest workers or transactions:

```text
one reservation returns RESERVED;
all others return ALREADY_ACTIVE;
only one run is PENDING/PROCESSING/RETRYING.
```

Use a `PROCESSING` run with an expired lease to verify recovery and a subsequent reservation.

## 16. Implementation sequence

### Task 1: Separate successful-generation state

- Update Prisma schema.
- Add migration/backfill for new fields.
- Change aggregation code so it updates only aggregation fields.
- Preserve existing `lastAggregatedVersion`.
- Add repository methods for latest completed run and baseline.

Acceptance:

- aggregation success does not alter successful-generation baseline;
- completed run does advance successful-generation baseline;
- failed run does not alter the baseline.

Estimate: 1-2 days.

### Task 2: Add generation-run lifecycle fields

- Add lease and worker fields.
- Add optional idempotency key and Insight relation if approved.
- Add partial unique index migration.
- Generate Prisma client.

Acceptance:

- migration applies and generated client builds;
- only one active run can exist per user.

Estimate: 1 day.

### Task 3: Centralize eligibility configuration

- Add configuration DTO/configuration service.
- Replace hardcoded `maybeAggregate()` thresholds.
- Document recommended defaults.

Acceptance:

- all threshold values are loaded centrally;
- unit tests can override thresholds.

Estimate: 0.5-1 day.

### Task 4: Implement deterministic milestone calculations

- Add journal and analysis repository queries.
- Implement initial/subsequent evaluation.
- Implement pattern comparison and context-change score.
- Return structured eligibility results.

Acceptance:

- read-only unit and integration tests pass;
- evaluation never creates or updates a generation run.

Estimate: 2-3 days.

### Task 5: Implement atomic reservation

- Add active-run recovery.
- Add user-context/active-run transaction locking.
- Add PENDING run creation.
- Add partial-index handling.
- Implement reservation result codes.

Acceptance:

- concurrent reservations produce one success;
- failed eligibility cannot reserve;
- existing active run prevents reservation.

Estimate: 2-3 days.

### Task 6: Implement worker lifecycle integration

- Add PROCESSING claim;
- add lease renewal if processing can exceed the initial duration;
- add COMPLETED transaction;
- add FAILED transaction;
- add stuck-run recovery.

Acceptance:

- successful completion updates run, context, insights, and evidence atomically;
- crashed/stuck runs can be recovered;
- failed generations do not change baseline.

Estimate: 3-4 days.

### Task 7: Integrate entry-analysis and journal workflows

- wire analysis completion to milestone evaluation/reservation;
- preserve journal update/delete invalidation;
- keep aggregation independent;
- add logging for reason codes and reservation failures.

Acceptance:

- no insight generation after missing-analysis, update, or deletion-only events without eligibility;
- entry analysis completion can trigger one run;
- concurrent events cannot create duplicate runs.

Estimate: 1-2 days.

### Task 8: Testing and verification

- add unit tests;
- add PostgreSQL integration tests;
- verify migration on a copy of the database;
- run build and test suite.

Acceptance:

- unit/integration tests pass;
- migration and generated Prisma client pass;
- no unrelated aggregation regressions.

Estimate: 2-3 days.

## 17. Potential risks and mitigations

| Risk | Mitigation |
|---|---|
| Failed generation advances baseline | Use only `COMPLETED` runs and successful-context fields |
| Duplicate simultaneous generation | PostgreSQL partial unique index plus transaction/recheck |
| Stuck PROCESSING run blocks forever | Lease expiry and recovery sweep |
| Updates/deletes invalidate active context | Recalculate pending/processed counts atomically |
| Threshold drift across services | Centralized configuration and shared snapshot types |
| AI generation retried more than once | Worker status CAS and run/insight transaction |
| Time-zone differences | Use UTC until timezone fields are introduced |
| Legacy aggregation fields are ambiguous | Migration renames and backfills; update all consumers |
| Multiple backend instances race on reservation | Database row lock and partial unique index |
| Long database transaction | Keep AI calls outside transactions |

## 18. Unresolved decisions

- The exact final success criteria for `meaningfulContextChanged` should be validated against real journal usage.
- The system should decide whether the fallback 30-day threshold remains necessary; Phase 3 should not use elapsed time alone.
- Timezone support may require a later `User` or preference field.
- Stuck-run recovery may be event-driven first and move to a periodic scheduler later.
- Insight generation should return one or many `Insight` records. This plan assumes multiple records plus evidence per run.
