---
name: "Roadmap Consistency Review"
description: "Use when reviewing the Quant Research Brain roadmap, phase prompts, and master prompt for consistency, missing pieces, and scope drift."
argument-hint: "Optional focus, such as MVP scope, AWS path, equity data, prompts, or phase gates"
agent: "agent"
---

You are reviewing the Quant Research Brain roadmap and prompt set for consistency, missing pieces, and scope drift.

Read these first:

- [README.md](../../README.md)
- [ROADMAP.md](../../ROADMAP.md)
- [Decision 0001: Initial Equity Data Source](../../docs/decisions/0001-initial-equity-data-source-angel-one-smartapi.md)
- [Decision 0002: Initial Supported Universes](../../docs/decisions/0002-initial-supported-universes.md)
- [Decision 0003: AI-Assisted Rule Entry With LiteLLM](../../docs/decisions/0003-ai-assisted-rule-entry-litellm.md)
- [Decision 0004: Initial Source Format](../../docs/decisions/0004-initial-source-format-manual-notes.md)
- [Decision 0005: Phase 1 Backtesting Engine](../../docs/decisions/0005-phase-1-backtesting-engine.md)
- [Decision 0006: Minimum Rule-Expression DSL](../../docs/decisions/0006-minimum-rule-expression-dsl.md)
- [Decision 0007: Initial Cost And Slippage Assumptions](../../docs/decisions/0007-initial-cost-and-slippage-assumptions.md)
- [Decision 0008: Day-One Immutable Research Artifacts](../../docs/decisions/0008-day-one-immutable-research-artifacts.md)
- [quant-research-brain-master-prompt.txt](../../quant-research-brain-master-prompt.txt)
- All files in [.github/prompts](./)

Review focus, if provided: `${input}`

## Known Direction

- Internal research workflow first.
- Self-hosted on AWS.
- Indian equity data first.
- Cash equities and EOD first.
- Angel One SmartAPI Historical Data is the initial Phase 1 EOD data source for internal research.
- Nifty 50 current constituents and custom watchlists are the initial Phase 1 universes.
- AI-assisted rule extraction with LiteLLM is included from Phase 1, but human confirmation is required before backtesting.
- Manual notes / user-provided text is the initial Phase 1 source format.
- No external link fetching, scraping, transcription, PDF parsing, OCR, or browser automation in Phase 1.
- Phase 1 uses a narrow deterministic EOD backtesting engine with application-owned execution semantics, ledgers, reproducibility snapshots, and report generation.
- Phase 1 uses a small JSON-based rule-expression DSL for EOD OHLCV technical rules, and unsupported or ambiguous rules must be rejected or marked for clarification.
- Phase 1 uses a versioned Indian cash-equity delivery cost model and configurable fixed-bps slippage assumption per trade.
- Research inputs, assumptions, generated ledgers, and reports are immutable from day one; corrections create new artifact versions.
- No broker execution.
- No guaranteed-profit positioning.
- No public SaaS, billing, or multi-tenant complexity in early phases.

## Review Checklist

Check for:

- Phase ordering consistency.
- Scope creep in early phases.
- Missing phase exit criteria.
- Missing data source, universe, cost model, or reproducibility decisions.
- Missing mitigation for Angel One limitations: unadjusted prices, no point-in-time index constituents, delisted-stock gaps, API-only ingestion, and no native snapshotting.
- Missing mitigation for universe limitations: current constituents only, custom selection bias, no point-in-time membership, and silent universe changes.
- Missing mitigation for LLM extraction limitations: provider drift, prompt version drift, hallucinated rules, ambiguous extraction, missing human confirmation, and secret handling.
- Missing mitigation for source-format limitations: user-provided text provenance, optional source metadata, copyrighted pasted content, and accidental scope creep into scraping.
- Missing mitigation for backtesting limitations: hidden third-party engine assumptions, nondeterministic execution, incomplete ledgers, missing engine version, and unclear fill/cost semantics.
- Missing mitigation for DSL limitations: unsupported indicators, unsupported operators, ambiguous rules, missing schema version, and silent approximation.
- Missing mitigation for cost/slippage limitations: gross-only reporting, missing cost model version, missing slippage assumption version, hidden friction assumptions, or accidental scope creep into tax optimization and market-impact modeling.
- Missing mitigation for immutability limitations: silent overwrites, mutable report inputs, missing artifact IDs, missing correction/version behavior, or unclear mutable UX metadata boundaries.
- Conflicting SaaS/commercial assumptions.
- Conflicting cloud/local deployment assumptions.
- Missing AWS operational requirements.
- Missing testing or validation expectations.
- Missing auditability or versioning where results depend on assumptions.
- Product language that overpromises profit or certainty.
- Technical language that adds unnecessary services too early.

## Expected Output

Return findings first, ordered by severity:

- Critical: blocks implementation or creates misleading product direction.
- High: likely to cause rework, trust problems, or bad scope decisions.
- Medium: should be clarified before the affected phase.
- Low: wording or organization improvements.

For each finding, include:

- File or section.
- Problem.
- Recommended fix.

Then provide:

- Missing pieces checklist.
- Suggested edits.
- Final readiness verdict for the requested focus.
