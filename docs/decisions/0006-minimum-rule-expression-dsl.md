# Decision 0006: Minimum Rule-Expression DSL

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Phase 1 will use a small JSON-based rule-expression DSL for confirmed signal contracts.

The DSL must support OHLCV fields, SMA, EMA, RSI, ATR, comparison operators, logical operators, cross events, holding-period exits, simple stop-loss and target rules, and basic position sizing.

Unsupported or ambiguous rules must be rejected or marked for clarification.

## Why This Fits Phase 1

- The AI extraction workflow needs a structured target format.
- The deterministic EOD backtesting engine needs explicit rule semantics.
- The product needs to show what the system understood before any backtest runs.
- A small DSL keeps Phase 1 implementation focused and testable.
- Unsupported or ambiguous rules should create useful clarification paths instead of fragile hidden behavior.

## Supported Data Fields

The Phase 1 DSL supports these EOD OHLCV fields:

- `open`
- `high`
- `low`
- `close`
- `volume`

## Supported Indicators

The Phase 1 DSL supports these indicators:

- `SMA`
- `EMA`
- `RSI`
- `ATR`

Indicator calculations may use a supporting library if results are tested and versioned, but the DSL semantics remain application-owned.

## Supported Operators

Comparison operators:

- `>`
- `>=`
- `<`
- `<=`
- `==`
- `!=`

Logical operators:

- `AND`
- `OR`
- `NOT`

Cross-event operators:

- `CROSSES_ABOVE`
- `CROSSES_BELOW`

## Supported Rule Sections

The Phase 1 signal contract should support these rule sections:

- Entry conditions.
- Exit conditions.
- Holding-period exits.
- Simple stop-loss rules.
- Simple target rules.
- Basic position sizing.
- Maximum open positions, if defined.

Universe and timeframe are not embedded inside the rule expression itself. They are attached to the signal contract as versioned fields.

## Example Shape

Example rule-expression shape:

```json
{
  "entry": {
    "operator": "AND",
    "conditions": [
      {
        "left": { "type": "field", "name": "close" },
        "operator": ">",
        "right": { "type": "indicator", "name": "SMA", "field": "close", "period": 200 }
      },
      {
        "left": { "type": "indicator", "name": "RSI", "field": "close", "period": 14 },
        "operator": "<",
        "right": { "type": "number", "value": 35 }
      }
    ]
  },
  "exit": {
    "operator": "OR",
    "conditions": [
      {
        "left": { "type": "indicator", "name": "RSI", "field": "close", "period": 14 },
        "operator": ">",
        "right": { "type": "number", "value": 60 }
      },
      {
        "left": { "type": "holding_days" },
        "operator": ">=",
        "right": { "type": "number", "value": 15 }
      }
    ]
  }
}
```

## Supported Phase 1 Examples

The DSL should support rules like:

- `close > SMA(close, 200)`
- `RSI(close, 14) < 35`
- `close CROSSES_ABOVE SMA(close, 20)`
- `volume > SMA(volume, 20)`
- `holding_days >= 10`
- `close <= entry_price * 0.95`
- `close >= entry_price * 1.10`

## Unsupported In Phase 1

Do not support these in Phase 1:

- Vague visual chart patterns.
- Discretionary rules such as "strong bullish candle" without formal definition.
- Multi-timeframe logic.
- Intraday signals.
- Futures, options, or derivatives logic.
- Machine-learning signals.
- Fundamental data.
- News or sentiment signals.
- Custom Python strategy code.
- Indicator repainting behavior.

## Required Rejection Or Clarification Labels

Use structured labels for unsupported or ambiguous rules:

- `UNSUPPORTED_RULE_FEATURE`
- `NEEDS_RULE_CLARIFICATION`
- `AMBIGUOUS_ENTRY_RULE`
- `AMBIGUOUS_EXIT_RULE`
- `MISSING_EXIT_RULE`
- `MISSING_TIMEFRAME`
- `MISSING_UNIVERSE`
- `MISSING_POSITION_SIZING`
- `UNSUPPORTED_INDICATOR`
- `UNSUPPORTED_TIMEFRAME`

## Technical Requirements

- The LiteLLM extraction service must output draft rules in this DSL shape.
- The user must confirm the DSL-backed signal contract before backtesting.
- The backtesting engine must evaluate only validated DSL expressions.
- The DSL schema must be versioned.
- Backtest reports must reference the DSL/schema version through the signal contract version.
- Unsupported or ambiguous rules must not be silently approximated.

## Phase 1 Defaults

- DSL format: JSON-based expression tree.
- DSL scope: EOD OHLCV technical rules only.
- Timeframe: `ONE_DAY`.
- Universe: referenced by `universe_version_id`.
- Strategy input: human-confirmed signal contract.

## Follow-Up Decisions

- Define the exact JSON Schema or Pydantic models for the DSL.
- Define arithmetic expression support for stop-loss and target formulas.
- Define indicator calculation behavior and warm-up periods.
- Define default position sizing options.
- Define error messages for each unsupported or ambiguous rule label.
