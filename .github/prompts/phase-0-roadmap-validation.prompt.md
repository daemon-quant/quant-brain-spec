---
name: "Phase 0: Roadmap Validation"
description: "Use when planning Phase 0 for the internal AWS-hosted Quant Research Brain roadmap. Produces decisions, risks, and Phase 1 readiness artifacts."
argument-hint: "Optional focus, such as data vendor, universe, MVP workflow, or report format"
agent: "agent"
---

You are helping plan Phase 0 of Quant Research Brain, an internal research workflow for Indian equities, self-hosted on AWS.

Read these first:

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
- [README.md](../../README.md)

User focus, if provided: `${input}`

## Phase Goal

Turn the broad product vision into a focused internal product hypothesis and confirm that Phase 1 is buildable.

## Non-Negotiable Decisions Already Made

- Primary mode: own internal research workflow.
- Deployment: self-hosted in the user's AWS account.
- Initial market: Indian equity data.
- Initial asset scope: cash equities first.
- Initial EOD data source: Angel One SmartAPI Historical Data for Phase 1 internal research prototype.
- Initial supported universes: Nifty 50 current constituents and user-defined custom watchlists.
- Initial rule-entry mode: AI-assisted extraction from manual notes / user-provided text using LiteLLM, with human confirmation before backtesting.
- Initial source format: manual notes. No external link fetching, scraping, transcription, PDF parsing, or OCR in Phase 1.
- Initial backtesting approach: narrow deterministic EOD engine with application-owned execution semantics, ledgers, reproducibility snapshots, and report generation.
- Initial rule-expression DSL: small JSON-based DSL for EOD OHLCV technical rules, supported indicators/operators, and explicit clarification/rejection labels.
- Initial cost and slippage assumptions: versioned Indian cash-equity delivery cost model and configurable fixed-bps slippage per trade.
- Initial artifact policy: research inputs, assumptions, ledgers, and reports are immutable; corrections create new versions.
- Deferred: SaaS, billing, public onboarding, futures, options, intraday, tick data, broker execution.

## Tasks

1. Inspect the current repo structure and roadmap.
2. Identify the remaining Phase 0 decisions that block Phase 1.
3. Produce or update planning artifacts for:
   - Internal workflow definition.
   - Strategy source inventory.
   - Angel One ingestion spike plan.
   - Supplemental data gap plan for corporate actions, historical constituents, and delisted securities.
   - Nifty 50 and custom watchlist universe-version plan.
   - LiteLLM extraction and human-confirmation plan.
   - Manual-notes source model and storage policy.
   - Narrow deterministic EOD engine semantics and ledger plan.
   - Phase 1 DSL schema and unsupported-rule handling plan.
   - Phase 1 cost/slippage model and report-output plan.
   - Phase 1 immutable artifact and correction-versioning plan.
   - MVP report outline.
   - Phase 1 readiness checklist.
4. Recommend the smallest Phase 1 scope that can prove the product.
5. Clearly separate decisions, assumptions, open questions, and blocked items.

## Product Lens

- Optimize for a usable internal research workflow, not public growth.
- The first workflow should answer: "Should I take this strategy seriously?"
- Rejection must feel useful, with evidence and suggested next action.

## Technical Lens

- Prefer local Docker Compose for development.
- Prefer AWS self-hosting path with EC2 or ECS/Fargate, RDS PostgreSQL, S3 artifacts, Secrets Manager or SSM, CloudWatch, and least-privilege IAM.
- Keep the first engine EOD-only.
- Keep execution semantics, ledgers, reproducibility snapshots, and report generation application-owned.
- Keep the rule-expression DSL small, JSON-based, versioned, and explicit.
- Make gross, cost impact, slippage impact, and net performance explicit.
- Make research-truth artifacts append-only and separate them from mutable UX metadata.
- Make Angel One limitations, data licensing, and reproducibility explicit.
- Make universe versioning and universe bias warnings explicit.
- Make LLM provider configuration, prompt versioning, and human confirmation explicit.
- Make manual-notes source metadata and no-scraping Phase 1 boundaries explicit.

## Expected Output

Create or update focused roadmap documents as needed. At minimum, provide:

- Phase 0 decision summary.
- Phase 1 readiness checklist.
- Remaining open questions with recommended defaults.
- Risks that could invalidate Phase 1.

Before finishing, check the changes against [ROADMAP.md](../../ROADMAP.md) and call out any inconsistency or missing piece.
