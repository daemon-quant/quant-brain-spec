# Decision 0008: Day-One Immutable Research Artifacts

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Phase 1 treats research inputs, assumptions, generated ledgers, and reports as immutable artifacts from day one.

Corrections must create new artifact versions. Existing artifacts must not be silently overwritten.

Mutable UX metadata may change, but anything that affects a research result must be append-only, versioned, and traceable.

## Why This Fits Phase 1

- The product sells research trust and reproducibility.
- Backtest results are only useful if their exact inputs can be reconstructed later.
- Silent overwrites make result drift impossible to debug.
- Immutable artifacts keep early architecture honest without requiring enterprise governance.
- Versioned corrections let bad data or bad assumptions be fixed without erasing history.

## Immutable From Day One

These artifacts must be immutable once created:

- Raw Angel One market data snapshots.
- Normalized OHLCV data snapshots.
- Universe versions.
- Manual strategy source input.
- AI extraction artifacts.
- Confirmed signal contracts.
- DSL schema versions.
- Cost model versions.
- Slippage assumption versions.
- Backtest run configurations.
- Signal ledgers.
- Trade ledgers.
- Position ledgers.
- Cost ledgers.
- Benchmark configurations used by reports.
- Reproducibility snapshots.
- Report payloads and report artifacts.

## Mutable Metadata Allowed

These may remain mutable because they do not define historical research truth:

- Strategy display name.
- Tags.
- UI notes.
- Favorite/archive flags.
- Dashboard ordering.
- User interface preferences.

Human review comments and lifecycle changes should be append-only events, not in-place edits, when they affect research decisions.

## Correction Rule

Use this rule everywhere:

```text
old artifact + correction = new artifact version
```

Examples:

- If a Nifty 50 constituent list was wrong, create a new universe version and mark the old one as superseded.
- If a corporate action adjustment policy changes, create a new normalized data snapshot.
- If a user changes a confirmed rule, create a new signal contract version.
- If fee or slippage assumptions change, create a new cost model or slippage assumption version.
- If a backtest is rerun with corrected inputs, create a new backtest run and report artifact.

The old artifact may be marked as superseded, invalid, low confidence, or replaced by a newer version, but it must remain readable for audit and reproducibility.

## Technical Requirements

- Immutable artifacts must have stable identifiers.
- Immutable artifacts must have created timestamps.
- Immutable artifacts must include enough metadata to identify their source and version.
- Versioned artifacts should include a deterministic hash or checksum where practical.
- Backtest runs must reference artifact IDs, not mutable names or current defaults.
- Reports must link to the exact artifact versions used to generate them.
- Updates that affect research truth must create new rows or objects, not update existing artifacts in place.
- Superseded or invalid artifacts must be labeled explicitly instead of deleted from history.

## Storage Guidance

- PostgreSQL should store artifact metadata, relationships, status labels, hashes, and queryable fields.
- Object storage should store larger payloads such as raw responses, generated ledgers, charts, report payloads, and reproducibility snapshots when they become too large for relational storage.
- Local development may use local object storage or filesystem-backed artifacts, but the same immutability rules apply.
- AWS deployments should use S3 object keys that include stable artifact IDs or version IDs.

## Scope Limits

Do not build these in Phase 1:

- Full enterprise retention policy management.
- Legal hold workflows.
- Multi-user approval governance.
- Complex data lineage graph UI.
- Automated artifact pruning.

## Phase 1 Defaults

- Research artifacts are append-only.
- Corrections create new versions.
- Reports reference exact artifact IDs.
- Mutable UX metadata is allowed only outside research-truth artifacts.
- Superseded artifacts remain readable.

## Follow-Up Decisions

- Define exact table schemas for artifact metadata and artifact relationships.
- Define object storage key conventions for immutable artifacts.
- Define superseded, invalid, and low-confidence status labels.
- Define retention and backup policy for immutable artifacts.
- Define the minimum audit event schema for human confirmation and correction actions.
