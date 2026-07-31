# Decision 0002: Initial Supported Universes

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Support these universes first:

1. Nifty 50 current constituents.
2. User-defined custom watchlists.

The universe model must be versioned from day one so Nifty 100, Nifty 500, all NSE cash equities, sector universes, liquidity-filtered universes, and point-in-time historical universes can be added later without changing the backtesting engine.

## Why This Fits Phase 1

- Nifty 50 gives the prototype a stable, liquid, recognizable default universe.
- Custom watchlists make the internal workflow useful immediately for personal research.
- Both options are manageable with Angel One SmartAPI active symbol-token constraints.
- The scope avoids pretending the system has survivorship-free Nifty 500 or all-NSE coverage before that data foundation exists.
- The choice keeps Phase 1 small while preserving a path to broader universes later.

## Product Impact

Phase 1 reports must clearly label the universe used.

Nifty 50 reports must state whether the test used current constituents, not point-in-time historical constituents.

Custom watchlist reports must include a selection-bias warning because user-selected stocks may be cherry-picked, intentionally or accidentally.

The product should not imply that results from Nifty 50 or custom watchlists generalize to all Indian equities.

## Technical Requirements

- Store universes separately from strategies and backtest runs.
- Store every universe as a versioned artifact.
- Backtest runs must reference a `universe_version_id`, not a hard-coded list of symbols.
- Keep the universe definition independent from the backtesting engine.
- Store source, symbol list, effective date, creation timestamp, version hash, and bias warnings.
- Support future universe types without schema redesign.

## Phase 1 Defaults

Use these universe types:

- `NIFTY_50_CURRENT_CONSTITUENTS`
- `CUSTOM_WATCHLIST`

Use these warning labels where applicable:

- `CURRENT_CONSTITUENTS_ONLY`
- `NO_POINT_IN_TIME_MEMBERSHIP`
- `CUSTOM_SELECTION_BIAS_RISK`
- `SURVIVORSHIP_BIAS_RISK`

## Future Universes

The roadmap should allow later additions:

- Nifty 100.
- Nifty 500.
- All NSE cash equities.
- Sector-specific universes.
- Liquidity-filtered universes.
- Market-cap-filtered universes.
- Screener-derived universes.
- Point-in-time historical index universes.

These future universes should be added as new universe definitions and versions, not by changing backtest logic.

## Follow-Up Decisions

- Decide the source for the initial Nifty 50 constituent list.
- Decide whether Phase 1 stores the current Nifty 50 list manually, imports it from a file, or fetches it through an ingestion job.
- Decide the custom watchlist input format: manual symbol entry, CSV upload, or both.
- Decide how universe version hashes are computed.
