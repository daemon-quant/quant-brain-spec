---
name: "Phase 1: Single Strategy Truth Report"
description: "Use when planning or implementing Phase 1: the first internal single-strategy validation workflow and report."
argument-hint: "Optional focus, such as scaffold app, schema, backtest runner, report page, or AWS baseline"
agent: "agent"
---

You are helping plan or implement Phase 1 of Quant Research Brain: the Single Strategy Truth Report.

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

Deliver the smallest useful internal product: enter manual strategy notes, use AI to draft the structured rule, confirm its assumptions, run a deterministic EOD backtest, and produce a clear pass/fail/clarify report.

## Required Product Capabilities

- AI-assisted manual-notes strategy intake using LiteLLM.
- Strategy clarification workflow.
- Human review and confirmation before backtest.
- Rule preview before testing.
- Verdicts: REJECT, NEEDS_CLARIFICATION, RESEARCH_ONLY, PAPER_TEST_CANDIDATE.
- Explainable rejection reasons.
- One polished strategy report page.
- Saved strategy registry with status and report history.

## Required Technical Capabilities

- FastAPI backend.
- React or Next.js frontend.
- PostgreSQL database.
- Local Docker Compose setup.
- AWS self-hosted deployment baseline.
- LiteLLM extraction adapter configured through environment variables.
- Strategy extraction table or artifact model.
- `MANUAL_NOTES` source type and `USER_PROVIDED_TEXT` ingestion method.
- Source metadata model with optional source URL, author/channel, site name, captured timestamp, and user notes.
- Angel One SmartAPI EOD OHLCV ingestion spike.
- Raw candle snapshot table or artifact storage.
- Strategy intake table.
- Signal contract table.
- Versioned JSON rule-expression DSL schema.
- Universe and universe version tables.
- Backtest run table.
- Report artifact table.
- Immutable artifact metadata and relationship model for raw data, normalized data, source input, extraction output, signal contracts, assumptions, ledgers, and reports.
- India-specific cash-equity delivery cost model v1.
- Fixed-bps slippage assumption model v1.
- Benchmark comparison against Nifty 50 and the selected universe benchmark.
- Narrow deterministic EOD backtesting engine built around confirmed signal contracts.
- Application-owned execution semantics, cost application, trade ledger, position ledger, signal ledger, cost ledger, reproducibility snapshot, and report generation.
- Validation for missing entry, exit, universe, timeframe, and risk assumptions.
- DSL validation for OHLCV fields, SMA, EMA, RSI, ATR, comparison operators, logical operators, cross events, holding-period exits, simple stop-loss/target rules, and basic position sizing.
- Rejection or clarification handling for unsupported indicators, unsupported operators, ambiguous rules, and unsupported rule features.
- Extraction metadata tracking: model, provider, prompt version, timestamp, confidence, and ambiguity flags.
- Source metadata tracking for original manual notes separately from extracted rules.
- Report warnings for Angel One limitations: unadjusted prices, survivorship-bias risk, no historical index membership, and active symbol-token dependency.
- Report warnings for universe limitations: current-constituent-only Nifty 50, custom selection-bias risk, and no point-in-time membership.
- Report fields for gross performance, cost impact, slippage impact, net performance, cost model version, and slippage assumption version.
- Append-only correction behavior: updated research inputs or assumptions create new artifact versions instead of overwriting existing report inputs.

## Scope Limits

Do not build yet:

- Fully automated extraction from every source type.
- External link fetching, scraping, transcription, PDF parsing, OCR, and browser automation for strategy collection.
- Advanced AI strategy generation.
- Backtests from unconfirmed AI output.
- Hidden reliance on a third-party backtesting engine for canonical report results.
- Silent approximation of unsupported or ambiguous rules.
- Intraday costs, derivatives costs, tax optimization, liquidity-based slippage, spread modeling, and market-impact modeling.
- Silent in-place overwrites of research-truth artifacts.
- Paper trading engine.
- External alert ingestion.
- Multi-user approval workflows.
- Broker execution.

## Implementation Guidance

If no implementation exists, propose the smallest modular monolith structure before creating files. Prefer simple, explicit schemas and services over premature abstractions.

The first implementation should make these flows possible:

1. Create a strategy idea from manual notes / user-provided text.
2. Use LiteLLM to draft a structured extraction and signal contract using the Phase 1 JSON rule-expression DSL.
3. Show missing assumptions, ambiguity flags, model/provider metadata, and confidence notes.
4. Reject or mark unsupported/ambiguous DSL features for clarification.
5. Require user edits or confirmation before the draft becomes backtestable.
6. Select a versioned Nifty 50 or custom-watchlist universe.
7. Run a deterministic EOD backtest when assumptions and universe are complete.
8. Generate signal, trade, position, and cost ledgers.
9. Generate a report with gross performance, cost impact, slippage impact, net performance, benchmark comparison, universe warnings, assumptions, reproducibility snapshot, and verdict.
10. Save immutable artifacts and report history; corrections create new artifact versions.

## Expected Output

Depending on the user's request, either plan or implement the smallest coherent Phase 1 slice. Include:

- Files changed or proposed.
- Data model and API decisions.
- LiteLLM configuration and extraction decisions.
- Rule-expression DSL schema and validation decisions.
- Cost/slippage model and reporting decisions.
- Immutable artifact and correction-versioning decisions.
- Backtesting engine semantics and ledger decisions.
- Report/verdict behavior.
- Tests or validation commands.
- Remaining risks and next steps.

Before finishing, check for consistency with Phase 0 decisions and [ROADMAP.md](../../ROADMAP.md). Call out any missing blocker, especially LiteLLM configuration, DSL schema, extraction schema, human confirmation, Angel One ingestion, universe, cost model, slippage assumptions, immutable artifact handling, corporate actions, survivorship bias, or reproducibility gaps.
