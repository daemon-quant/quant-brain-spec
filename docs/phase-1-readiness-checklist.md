# Phase 1 Readiness Checklist

Use this as the restart point before implementation. The goal is to close only the decisions that unblock a narrow Phase 1 build, then stop planning and build the first vertical slice.

## Current Accepted Decisions

- [Decision 0001: Initial Equity Data Source](decisions/0001-initial-equity-data-source-angel-one-smartapi.md): Angel One SmartAPI Historical Data.
- [Decision 0002: Initial Supported Universes](decisions/0002-initial-supported-universes.md): Nifty 50 current constituents and custom watchlists.
- [Decision 0003: AI-Assisted Rule Entry With LiteLLM](decisions/0003-ai-assisted-rule-entry-litellm.md): LiteLLM-backed draft extraction with human confirmation.
- [Decision 0004: Initial Source Format](decisions/0004-initial-source-format-manual-notes.md): manual notes / user-provided text first.
- [Decision 0005: Phase 1 Backtesting Engine](decisions/0005-phase-1-backtesting-engine.md): narrow deterministic EOD engine with application-owned semantics.
- [Decision 0006: Minimum Rule-Expression DSL](decisions/0006-minimum-rule-expression-dsl.md): small JSON rule-expression DSL.
- [Decision 0007: Initial Cost And Slippage Assumptions](decisions/0007-initial-cost-and-slippage-assumptions.md): cash-equity delivery cost model and fixed-bps slippage.
- [Decision 0008: Day-One Immutable Research Artifacts](decisions/0008-day-one-immutable-research-artifacts.md): append-only research artifacts.

## Recommended First Task Tomorrow

- [ ] Create Decision 0009 for Phase 1 fill and position sizing assumptions.

Recommended default to consider:

> Long-only, EOD-only, no leverage, no shorting, no partial fills. Signals are evaluated after the daily close. Trades are filled at the next trading day open adjusted by configured slippage. Missing entry fill candles skip the trade with a structured issue. Missing exit fill candles mark the run/report low confidence or requiring review. Strategies without explicit exit or position sizing are marked for clarification.

## Decisions To Close Before Building

- [ ] Fill assumptions: signal timing, fill timing, reference fill price, missing fill candle behavior, same-close prohibition, partial-fill policy.
- [ ] Position sizing: default sizing mode, max open positions, cash handling, capital insufficiency behavior, leverage/shorting limits.
- [ ] First report scope: web report only, or export/PDF in Phase 1.
- [ ] First internal workflow: personal research only, or collaborator-ready.
- [ ] First LLM provider/model for local development and AWS deployment through LiteLLM env vars.
- [ ] First Nifty 50 constituent source and update process.
- [ ] Custom watchlist input: manual entry, CSV upload, or both.

## Technical Specs To Draft

- [ ] Signal contract schema.
- [ ] Rule-expression DSL JSON Schema or Pydantic models.
- [ ] LiteLLM extraction output schema.
- [ ] Missing-assumption, ambiguity, and clarification label schema.
- [ ] Manual-notes source metadata schema.
- [ ] Universe version and universe hash schema.
- [ ] Cost/slippage model schema, including default `slippage_bps` and brokerage profile.
- [ ] Immutable artifact metadata and relationship schema.
- [ ] Backtest run configuration schema.
- [ ] Report payload schema and report verdict rules.

## Spikes To Run Before Or During Early Build

- [ ] Angel One SmartAPI ingestion spike: auth, rate limits, request windows, symbol-token handling, retries, and candle quality.
- [ ] Raw Angel One response snapshot and checksum experiment.
- [ ] Nifty 50 current constituent list import experiment.
- [ ] Golden dataset for one simple strategy and one edge-case strategy.

## Product Questions To Keep Small

- [ ] Are 30 to 50 real strategy examples available from the intended workflow?
- [ ] Which source format comes after manual notes: Chartink copied text, Chartink links, YouTube descriptions, blogs, or PDFs?
- [ ] How should reports expose uncertainty without overwhelming a serious retail trader?

## Known Doubts And Risks

- Angel One data may be unadjusted, incomplete around symbol changes, and weak for historical index membership.
- Current Nifty 50 constituents and custom watchlists create survivorship and selection-bias risk.
- The Phase 1 DSL is intentionally narrow; unsupported rules need helpful clarification paths.
- Fill assumptions can change strategy outcomes materially, so they should be conservative and visible.
- Planning can keep expanding. Once Decision 0009 and the first schemas are drafted, build a small vertical slice.

## Suggested Build Slice After Checklist

- [ ] Local Docker Compose skeleton.
- [ ] PostgreSQL schema for strategy intake, source input, signal contract, universe version, cost/slippage config, backtest run, artifacts, and report.
- [ ] LiteLLM adapter that returns draft extraction JSON.
- [ ] Human confirmation flow for signal contracts.
- [ ] Deterministic EOD backtest for one simple strategy over one versioned universe.
- [ ] Report page showing understood rule, assumptions, gross/cost/slippage/net result, warnings, ledgers, reproducibility snapshot, and verdict.
