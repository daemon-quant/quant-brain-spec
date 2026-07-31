# Decision 0005: Phase 1 Backtesting Engine

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Phase 1 will use a narrow deterministic EOD backtesting engine built around confirmed signal contracts.

Existing libraries may be used for data manipulation, validation, and indicator calculations, but execution semantics, costs, trade ledger, position ledger, reproducibility snapshots, and report generation remain application-owned.

## Why This Fits Phase 1

- The product sells trustworthy research reports, not quick charts.
- Confirmed signal contracts need an engine with explicit and auditable behavior.
- India-specific costs, slippage assumptions, Angel One data warnings, and universe warnings are core product behavior.
- A narrow engine keeps Phase 1 controllable while avoiding hidden assumptions from a general-purpose backtesting library.
- Deterministic execution is easier to test with golden datasets when the application owns the backtest semantics.

## Engine Scope

The Phase 1 engine should support only what is needed for the first validated workflow:

- EOD candles only.
- Indian cash equities only.
- Confirmed signal contracts only.
- Nifty 50 current constituents and custom watchlist universe versions.
- Angel One raw EOD OHLCV snapshots.
- Daily evaluation frequency.
- Basic indicators needed by the first strategy set.
- India-specific cash-equity delivery cost model v1.
- Fixed-bps slippage assumption model v1.
- Trade ledger.
- Position ledger.
- Signal ledger.
- Cost ledger.
- Benchmark comparison.
- Reproducibility snapshot.
- Report payload generation.

## Allowed Library Usage

Libraries may be used for supportive tasks:

- Data manipulation.
- Schema validation.
- Numeric calculations.
- Indicator calculation, if results are tested and versioned.
- Chart generation.

The application must own:

- Signal evaluation semantics.
- Order/fill assumptions.
- Position lifecycle.
- Cost and slippage application.
- Trade ledger generation.
- Position ledger generation.
- Reproducibility snapshots.
- Backtest report generation.
- Verdict inputs.

## Product Impact

Reports can explain exactly how results were produced.

Backtest results should be described as deterministic research simulations, not execution predictions.

The report should expose every major assumption: data source, universe version, signal contract version, cost model version, slippage assumption version, benchmark config, engine version, and known data limitations.

## Technical Requirements

- Backtest runs must require a human-confirmed signal contract.
- Backtest runs must reference a universe version.
- Backtest runs must reference a data snapshot.
- Backtest runs must reference a cost model version.
- Backtest runs must reference a slippage assumption version.
- Backtest runs must produce trade, position, signal, and cost ledgers.
- Backtest runs must produce a reproducibility snapshot.
- Generated ledgers, reproducibility snapshots, and report artifacts must follow [Decision 0008: Day-One Immutable Research Artifacts](0008-day-one-immutable-research-artifacts.md).
- The engine must be deterministic for the same inputs, versions, and configuration.
- Golden test datasets must verify engine behavior.

## Scope Limits

Do not build in Phase 1:

- Intraday or tick backtesting.
- Broker execution simulation beyond simple research fills.
- Margin, futures, options, or derivatives logic.
- Complex portfolio optimization.
- Distributed backtesting.
- A general-purpose strategy coding framework.
- Hidden reliance on a third-party backtesting engine for canonical report results.

## Phase 1 Defaults

- Engine type: `NARROW_DETERMINISTIC_EOD_ENGINE`.
- Input strategy type: confirmed signal contract.
- Input data type: versioned EOD OHLCV snapshots.
- Output artifacts: signal ledger, trade ledger, position ledger, cost ledger, benchmark comparison, report payload, reproducibility snapshot.

## Follow-Up Decisions

- Use [Decision 0006: Minimum Rule-Expression DSL](0006-minimum-rule-expression-dsl.md) for the first supported indicator set.
- Use [Decision 0007: Initial Cost And Slippage Assumptions](0007-initial-cost-and-slippage-assumptions.md) for Phase 1 cost and slippage model details.
- Use [Decision 0008: Day-One Immutable Research Artifacts](0008-day-one-immutable-research-artifacts.md) for generated ledger, snapshot, and report artifact immutability.
- Decide whether Phase 1 indicator calculations are internal or library-backed.
- Define the first fill assumptions.
- Define the first position sizing rules.
- Define golden dataset scenarios for engine validation.
