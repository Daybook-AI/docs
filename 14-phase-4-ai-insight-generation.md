# Phase 4 - AI Insight Generation Implementation Summary

## Architecture overview

Phase 4 uses one generation pipeline:

```text
Reserved GenerationRun
  -> claim atomically as PROCESSING
  -> prepare deterministic context
  -> make one structured AI request
  -> parse and validate decisions
  -> process lifecycle decisions transactionally
  -> complete run and successful-generation baseline
```

The AI provider never receives database mutation capability and never modifies Prisma records directly.

## New services

- `InsightContextService` retrieves aggregated context, active and resolved insights, and relevant user-scoped journal evidence. It deduplicates evidence, ranks it deterministically, limits it to a configured evidence count, and applies a configurable token budget.
- `InsightResponseValidator` validates the response schema, allowed actions/categories, confidence, target ownership, evidence ownership, evidence availability, duplicate decisions, and evidence minimums.
- `InsightDecisionProcessor` applies validated CREATE, UPDATE, RETAIN, and RESOLVE decisions in a Prisma transaction and completes or rolls back lifecycle persistence with the generation run.
- `InsightGenerationService` claims a reserved run, prepares context, makes one AI request with controlled malformed-response/provider retries, validates output, persists decisions, and records success or failure metadata.

## Context structure

The prepared context contains:

- aggregated `UserInsightContext` data with only compacted top patterns and observations;
- active and resolved previous insights with IDs, category, title, description, confidence, lifecycle dates, and evidence journal IDs;
- deduplicated selected journal evidence with analysis ID, journal ID, date, summary, themes, emotional tone, suggested actions, and deterministic relevance score;
- context version and latest available analysis checkpoint;
- estimated input token count.

Raw journal JSON content is not sent. Entry analyses are the primary evidence discovery mechanism.

## Structured response contract

The prompt is versioned as `insight-generation-v1` and requests decisions in this contract:

```json
{
  "decisions": [
    {
      "action": "CREATE",
      "targetInsightId": null,
      "category": "habits",
      "title": "Concise title",
      "description": "Specific evidence-backed description",
      "reasoning": "Brief concise rationale",
      "confidence": 0.82,
      "evidence": {
        "supportingJournalIds": [12, 18],
        "contradictingJournalIds": [21]
      }
    }
  ]
}
```

The contract supports `CREATE`, `UPDATE`, `RETAIN`, and `RESOLVE`.

## Lifecycle behavior

- `CREATE` creates an active insight and supporting evidence.
- `UPDATE` changes meaningful insight fields and synchronizes supporting evidence.
- `RETAIN` makes no insight or evidence database writes.
- `RESOLVE` preserves the insight and evidence while setting resolved status and timestamp.

All valid lifecycle changes, generation-run completion, and the successful-generation baseline are persisted in one database transaction.

## Ownership and validation

Every decision is validated against the requested user:

- target insights must exist and belong to the user;
- evidence journal IDs must exist, belong to the user, and not be soft-deleted;
- evidence must originate from the prepared context or a previous-insight evidence reference;
- CREATE and UPDATE require at least two supporting journal IDs;
- duplicate target decisions and duplicate CREATE titles are rejected;
- invalid action, category, confidence, title, description, reasoning, and evidence fields are rejected.

Invalid decisions are discarded while valid decisions can still be processed. Malformed JSON and recoverable provider failures are retried once.

## Performance configuration

Environment configuration:

- `INSIGHT_CONTEXT_TOKEN_BUDGET`
- `INSIGHT_EVIDENCE_LIMIT`
- `INSIGHT_OUTPUT_TOKEN_BUDGET`
- `INSIGHT_RUN_LEASE_MINUTES`

Defaults:

- context budget: 6000 estimated tokens;
- evidence limit: 40 journals;
- output budget: 1800 tokens;
- generation lease: 15 minutes.

The conservative estimate is four characters per token. The context is compacted and evidence is removed from the lowest-relevance end before reaching the limit.

## Observability

`InsightGenerationRun` now records:

- context version;
- prompt version;
- processing duration;
- CREATE, UPDATE, RETAIN, and RESOLVE counts;
- validation errors;
- model and token usage.

Successful baseline fields are advanced only after transactional run completion. Failed runs do not advance the successful-generation baseline.

## Integration

After entry analysis completes, Phase 3 eligibility reserves a run and Phase 4 immediately claims and processes it in the same background promise.

## Testing

Focused tests cover:

- deterministic context evidence deduplication;
- valid CREATE output;
- evidence outside prepared context;
- evidence owned by another user;
- duplicate target decisions;
- malformed JSON;
- CREATE persistence and evidence creation;
- RETAIN writes;
- Phase 3 eligibility and reservation separation.

## Known limitations

- There is no external queue or periodic worker scheduler yet. Runs are triggered after entry-analysis completion and recovered by milestone/lease checks.
- Strict JSON Schema provider support is not used yet; the provider receives JSON mode plus a strict application-side validator.
- Evidence uses EntryAnalysis summaries and metadata, not original journal content. Original content can be added later if evidence summaries prove insufficient.
- Phrase-level theme comparison is deterministic rather than semantic.
