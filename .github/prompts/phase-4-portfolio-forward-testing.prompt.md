---
name: "Phase 4: Portfolio Context And Forward Testing"
description: "Use when planning or implementing Phase 4: portfolio fit, paper trading, forward testing, and decay criteria."
argument-hint: "Optional focus, such as portfolio simulation, paper trading, decay checks, or correlation view"
agent: "agent"
---

You are helping plan or implement Phase 4 of Quant Research Brain: Portfolio Context and Forward Testing.

Read these first:

- [ROADMAP.md](../../ROADMAP.md)
- [quant-research-brain-master-prompt.txt](../../quant-research-brain-master-prompt.txt)
- [README.md](../../README.md)

User focus, if provided: `${input}`

## Phase Goal

Evaluate whether promising strategies add value beyond standalone backtests, and track them through paper/forward testing before any external deployment.

## Required Product Capabilities

- Portfolio watchlist.
- Strategy correlation view.
- Marginal portfolio contribution summary.
- Paper trading view.
- Forward-test report with expected vs observed behavior.
- Decay warning language that is easy to understand.

## Required Technical Capabilities

- Portfolio evaluation model.
- Correlation matrix.
- Aggregate drawdown simulation.
- Capital allocation scenarios.
- Paper trading run model.
- Expected signal ledger.
- Simulated fills and cost assumptions.
- Rolling performance and decay checks.

## Scope Limits

Do not build yet:

- Broker execution.
- Automatic capital deployment.
- Complex institutional portfolio optimization.
- High-frequency processing.
- Public SaaS workflows.

## Product Guidance

This phase should answer:

- Does this strategy improve the existing research portfolio?
- Does it diversify or duplicate existing strategies?
- Does it reduce or worsen drawdown behavior?
- Is forward behavior consistent with backtest expectations?
- Should the strategy remain under observation, be revised, or be retired?

## Expected Output

Depending on the user's request, plan or implement a coherent Phase 4 increment. Include:

- Portfolio model and assumptions.
- Paper/forward-test event model.
- Expected signal ledger behavior.
- Decay criteria.
- UI/report changes.
- Tests or validation steps.

Before finishing, check that portfolio outputs are labeled as research support, not capital advice, and that all paper-trading assumptions are versioned.
