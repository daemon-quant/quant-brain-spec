# Decision 0007: Initial Cost And Slippage Assumptions

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Phase 1 will use a versioned Indian cash-equity delivery cost model with configurable statutory and broker charges, plus a configurable fixed slippage-bps assumption per trade.

Every backtest report must show gross performance, explicit cost impact, explicit slippage impact, and net performance.

Intraday equity costs, derivatives costs, tax optimization, liquidity-based slippage, spread modeling, and market-impact modeling are deferred.

## Why This Fits Phase 1

- The product promise depends on showing whether a strategy survives realistic friction.
- EOD strategies are better aligned with delivery-equity assumptions than intraday assumptions.
- Indian equity charges are material enough that gross-only backtests are misleading.
- A fixed-bps slippage assumption is simple, configurable, deterministic, and easy to explain.
- Versioned assumptions let reports remain reproducible as fee schedules or defaults change.

## Phase 1 Cost Model Scope

The first cost model is for Indian cash-equity delivery trades.

It should support configurable values for:

- Brokerage.
- Securities Transaction Tax, or STT.
- Exchange transaction charges.
- SEBI turnover charges.
- Stamp duty.
- GST on brokerage and applicable transaction charges.
- Depository participant charges, if modeled.
- Other broker-specific charges, if configured.

The model should be explicit about whether a charge applies on buy trades, sell trades, or both.

## Phase 1 Slippage Model Scope

The first slippage model is a fixed basis-points assumption applied per trade.

The default behavior should be direction-aware:

- Buy fill price = reference fill price adjusted upward by `slippage_bps`.
- Sell fill price = reference fill price adjusted downward by `slippage_bps`.

The exact default `slippage_bps` value is configurable and versioned. Reports must display the configured value.

## Required Report Outputs

Every Phase 1 backtest report should show:

- Gross return before costs and slippage.
- Brokerage impact.
- STT impact.
- Exchange charge impact.
- SEBI charge impact.
- Stamp duty impact.
- GST impact.
- Depository participant charge impact, if applied.
- Slippage impact.
- Total friction impact.
- Net return after costs and slippage.
- Cost model version.
- Slippage model version or slippage assumption version.

Reports must label costs and slippage as research assumptions, not execution guarantees.

## Technical Requirements

- Backtest runs must reference a cost model version.
- Backtest runs must reference a slippage assumption version.
- The cost ledger must separate statutory charges, broker charges, and slippage impact.
- The report payload must include both gross and net performance fields.
- The reproducibility snapshot must include cost and slippage assumptions.
- Cost and slippage calculations must be covered by deterministic tests.

## Scope Limits

Do not build these in Phase 1:

- Intraday equity cost model.
- Futures or options cost model.
- Tax-optimized reporting.
- Capital-gains tax modeling.
- Liquidity-based slippage.
- Bid-ask spread modeling.
- Market-impact modeling.
- Broker execution or execution-quality prediction.

## Phase 1 Defaults

- Market: Indian equities.
- Segment: cash equity.
- Trade style: delivery.
- Slippage model: fixed basis points per trade.
- Report view: gross result, cost impact, slippage impact, net result.

## Follow-Up Decisions

- Choose the exact default `slippage_bps` value.
- Choose the exact Phase 1 brokerage profile defaults.
- Decide whether depository participant charges are included in the default model or only as an optional configured charge.
- Define the first fill-price assumption used before slippage adjustment.
- Define golden test examples for Indian cash-equity cost calculations.
