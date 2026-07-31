# Decision 0001: Initial Equity Data Source

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Use Angel One SmartAPI Historical Data as the initial Indian equity EOD data source for Quant Research Brain Phase 1.

This decision is for the internal, self-hosted research workflow only. The data must not be redistributed, resold, or used as a raw data feed for a public commercial product.

## Source

Angel One SmartAPI Historical Data endpoint:

```text
/rest/secure/angelbroking/historical/v1/getCandleData
```

## Why This Fits Phase 1

- Supports Indian cash equities on NSE and BSE.
- Provides OHLCV candles.
- Daily interval supports up to 2,000 days per request, roughly 7 to 8 years.
- API access is free for an active Angel One account.
- Suitable for internal research, backtesting, and quantitative strategy development.
- Simple enough for a first ETL pipeline and deterministic report workflow.

## Known Limitations

- Data is unadjusted by default.
- Splits, bonuses, and other corporate actions are not reliably back-adjusted immediately.
- Historical Nifty 50, Nifty 500, or other point-in-time index constituents are not provided.
- Delisted or permanently suspended stocks may become unavailable because the API depends on active symbol tokens from the daily instruments master.
- No native bulk download is provided.
- No native snapshot or versioning system is provided.
- API ingestion must respect rate limits, commonly around 3 historical requests per second.

## Product Impact

Angel One is acceptable for a first internal strategy validator, but reports must expose data-confidence limits clearly.

Phase 1 reports should label Angel One based backtests as suitable for initial research triage, not final capital allocation.

Strategies tested only on current active symbols must include a survivorship-bias warning.

Strategies affected by splits, bonuses, or dividends must include a corporate-action adjustment warning until an adjustment pipeline exists.

## Technical Requirements

- Build an ETL wrapper that stores raw API responses.
- Snapshot and version ingested candles inside the local database or object storage.
- Store ingestion timestamp, source, interval, symbol token, exchange, request window, and response checksum.
- Keep raw candles separate from adjusted candles.
- Add an adjustment layer later for splits, bonuses, dividends, and symbol changes.
- Add a supplemental source later for historical index constituents and delisted securities.

## Phase 1 Default

Use Angel One for EOD OHLCV ingestion and clearly mark these limitations:

- `UNADJUSTED_PRICE_DATA`
- `SURVIVORSHIP_BIAS_RISK`
- `NO_HISTORICAL_INDEX_MEMBERSHIP`
- `ACTIVE_SYMBOL_TOKEN_DEPENDENCY`

## Follow-Up Decisions

- Use [Decision 0002: Initial Supported Universes](0002-initial-supported-universes.md) for the Phase 1 universe decision.
- Decide whether to supplement Angel One with NSE/BSE corporate action files.
- Decide how to reconstruct historical index constituents.
- Decide whether PostgreSQL is enough for Phase 1 candle storage or whether a separate analytical store is needed later.
