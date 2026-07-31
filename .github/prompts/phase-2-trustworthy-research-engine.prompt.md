---
name: "Phase 2: Trustworthy Research Engine"
description: "Use when planning or implementing Phase 2: data quality, reproducibility, bias checks, baselines, and deterministic research trust."
argument-hint: "Optional focus, such as data snapshots, golden tests, bias checks, baselines, or report confidence"
agent: "agent"
---

You are helping plan or implement Phase 2 of Quant Research Brain: the Trustworthy Research Engine.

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

Make the research outputs credible enough to trust repeated reports. This phase hardens data, determinism, baselines, bias warnings, and reproducibility.

## Required Product Capabilities

- Confidence labels on reports.
- Plain-language data-quality warnings.
- Gross result vs cost-adjusted result comparison.
- Parameter sensitivity summaries.
- Benchmark and simple baseline explanations.
- Rejection guidance with suggested fixes.

## Required Technical Capabilities

- Data snapshot tracking.
- Angel One raw candle ingestion with source metadata, request windows, symbol tokens, checksums, and ingestion timestamps.
- Corporate-action adjustment policy tracking.
- Supplemental data plan for splits, bonuses, dividends, symbol changes, historical index constituents, and delisted securities.
- Symbol mapping and trading calendar validation.
- Universe versioning.
- Universe warnings for current Nifty 50 constituents and custom watchlists.
- Rule-expression DSL schema versioning and validation tests.
- Golden test datasets.
- Backtest determinism tests.
- Golden tests for application-owned execution semantics, ledgers, cost application, and report payloads.
- Cost model versioning.
- Slippage assumption versioning.
- Slippage sensitivity tests.
- Baseline strategies:
  - Buy-and-hold universe.
  - Simple moving-average crossover.
  - Simple momentum.
- Bias checklist v1:
  - Lookahead.
  - Survivorship risk.
  - Missing exit.
  - Cherry-picked universe.
  - Insufficient trades.
  - High turnover.
- Report reproducibility snapshot v1.
- Backtesting engine version and semantics snapshot.
- DSL schema version and unsupported-rule validation evidence.
- Cost/slippage calculation evidence: gross performance, cost impact, slippage impact, and net performance.
- Immutable artifact IDs and relationship tracking for report inputs, assumptions, ledgers, and outputs.
- Superseded, invalid, and low-confidence artifact status labels.
- Extraction reproducibility metadata: provider, model, prompt version, raw input, draft output, and human confirmation state.
- Source reproducibility metadata: source type, ingestion method, original manual-notes hash, optional source metadata, and storage policy.

## Scope Limits

Do not build yet:

- Full portfolio allocation.
- Live alert reconciliation.
- Complex regime detection.
- Tax-optimized reporting beyond clearly labeled estimates.
- Broker execution.

## Implementation Guidance

Treat trust as the product. Any backtest or report must expose the versions, assumptions, and data constraints behind it.

Favor these outcomes:

1. Same confirmed signal contract + same universe + same data snapshot + same cost model = same report.
2. The system can explain why a result is high confidence, low confidence, or not usable.
3. Bias warnings are structured and evidence-backed, not vague disclaimers.
4. LLM extraction is auditable but never treated as confirmed until a human approves it.
5. Manual notes are auditable as user-provided text, not represented as automated external ingestion.
6. The canonical report does not depend on hidden third-party backtesting engine behavior.
7. Unsupported or ambiguous rules are rejected or marked for clarification instead of silently approximated.
8. Cost and slippage assumptions are versioned and visible, not buried inside net return.
9. Corrections create new artifact versions; old reports remain reproducible against old artifact IDs.

## Expected Output

Depending on the user's request, plan or implement a coherent Phase 2 increment. Include:

- Data/reproducibility model changes.
- Report changes.
- Tests and golden dataset strategy.
- Bias and data-quality coverage.
- Known limits and next steps.

Before finishing, check whether every report has a signal contract version, DSL schema version, universe version, data snapshot, cost model version, slippage assumption version, benchmark config, engine version, ledger artifacts, immutable artifact IDs, and reproducibility snapshot. Call out any missing piece.
