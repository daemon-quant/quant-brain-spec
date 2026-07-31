# Quant Brain Spec

Specification, product roadmap, and design authority for a research-first quant platform that produces deterministic, portable trading strategy research.

The long-term product is called **Quant Research Brain**. It is not a live trading engine, broker execution system, or guaranteed-profit system. It is a strategy validation and research discipline product for Indian equities.

The current roadmap is optimized for an internal research workflow, self-hosted on AWS, using Indian equity data first.

## Core Product Wedge

The first product should be a focused strategy validator:

> Paste or enter a trading strategy and get a brutally honest research report: clear rules, missing assumptions, realistic Indian costs, bias warnings, benchmark comparison, and a decision on whether the strategy deserves more time.

The roadmap intentionally starts smaller than the full platform vision. The first product should answer one question extremely well:

> Should I take this strategy seriously?

## Repository Documents

- [quant-research-brain-master-prompt.txt](quant-research-brain-master-prompt.txt): long-term product and architecture vision.
- [ROADMAP.md](ROADMAP.md): phased product and technical roadmap, including scope cuts, validation gates, and open questions.
- [Decision 0001: Initial Equity Data Source](docs/decisions/0001-initial-equity-data-source-angel-one-smartapi.md): Angel One SmartAPI decision, constraints, and follow-up data requirements.
- [Decision 0002: Initial Supported Universes](docs/decisions/0002-initial-supported-universes.md): Nifty 50 plus custom watchlists decision and future universe expansion path.
- [Decision 0003: AI-Assisted Rule Entry With LiteLLM](docs/decisions/0003-ai-assisted-rule-entry-litellm.md): Phase 1 AI-assisted extraction decision, LiteLLM provider abstraction, and human-confirmation requirement.
- [Decision 0004: Initial Source Format](docs/decisions/0004-initial-source-format-manual-notes.md): manual notes as the first source format, with external source adapters deferred.
- [Decision 0005: Phase 1 Backtesting Engine](docs/decisions/0005-phase-1-backtesting-engine.md): narrow deterministic EOD engine decision and application-owned execution semantics.
- [Decision 0006: Minimum Rule-Expression DSL](docs/decisions/0006-minimum-rule-expression-dsl.md): Phase 1 JSON rule DSL scope, supported operators, and unsupported-rule handling.
- [Decision 0007: Initial Cost And Slippage Assumptions](docs/decisions/0007-initial-cost-and-slippage-assumptions.md): Phase 1 Indian cash-equity delivery cost model and fixed-bps slippage assumptions.
- [Decision 0008: Day-One Immutable Research Artifacts](docs/decisions/0008-day-one-immutable-research-artifacts.md): append-only artifact policy for research inputs, assumptions, ledgers, and reports.
- [Phase 1 Readiness Checklist](docs/phase-1-readiness-checklist.md): remaining decisions, schemas, spikes, and first vertical-slice checklist.
- [.github/prompts](.github/prompts): reusable GitHub Copilot prompt files for planning, implementing, and reviewing each roadmap phase.

## Copilot Phase Prompts

Use these from VS Code Chat with `/` or `Chat: Run Prompt...`:

- [Phase 0: Roadmap Validation](.github/prompts/phase-0-roadmap-validation.prompt.md)
- [Phase 1: Single Strategy Truth Report](.github/prompts/phase-1-single-strategy-truth-report.prompt.md)
- [Phase 2: Trustworthy Research Engine](.github/prompts/phase-2-trustworthy-research-engine.prompt.md)
- [Phase 3: Strategy Funnel And Ranking](.github/prompts/phase-3-strategy-funnel-ranking.prompt.md)
- [Phase 4: Portfolio Context And Forward Testing](.github/prompts/phase-4-portfolio-forward-testing.prompt.md)
- [Phase 5: External Alert Reconciliation](.github/prompts/phase-5-alert-reconciliation.prompt.md)
- [Phase 6: Operational Platform Hardening](.github/prompts/phase-6-operational-hardening.prompt.md)
- [Roadmap Consistency Review](.github/prompts/roadmap-consistency-review.prompt.md)

## Roadmap Philosophy

- Preserve the strongest ideas: deterministic signal contracts, explicit universes, Indian cost modeling, bias checks, data-quality governance, and explainable rejection.
- Correct the biggest risks: excessive MVP scope, premature enterprise architecture, unclear first workflow, and trust risk from data or backtest errors.
- Start with a modular monolith and a narrow EOD Indian equity workflow.
- Deploy locally with Docker Compose first, then self-host in the user's AWS account.
- Expand into portfolio context, external alert reconciliation, and operational platform hardening only after the core report workflow proves useful.

## Current Status

This repo is currently a planning/specification repository. Implementation should begin only after the remaining Phase 0 MVP workflow, report, and schema decisions in [ROADMAP.md](ROADMAP.md) are answered.
