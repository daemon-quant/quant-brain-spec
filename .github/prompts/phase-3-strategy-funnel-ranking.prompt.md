---
name: "Phase 3: Strategy Funnel And Ranking"
description: "Use when planning or implementing Phase 3: strategy inbox, lifecycle states, batch evaluation, scoring, and ranking."
argument-hint: "Optional focus, such as lifecycle states, batch queue, ranking model, strategy comparison, or audit log"
agent: "agent"
---

You are helping plan or implement Phase 3 of Quant Research Brain: the Strategy Funnel and Ranking workflow.

Read these first:

- [ROADMAP.md](../../ROADMAP.md)
- [Decision 0005: Phase 1 Backtesting Engine](../../docs/decisions/0005-phase-1-backtesting-engine.md)
- [Decision 0007: Initial Cost And Slippage Assumptions](../../docs/decisions/0007-initial-cost-and-slippage-assumptions.md)
- [Decision 0008: Day-One Immutable Research Artifacts](../../docs/decisions/0008-day-one-immutable-research-artifacts.md)
- [quant-research-brain-master-prompt.txt](../../quant-research-brain-master-prompt.txt)
- [README.md](../../README.md)

User focus, if provided: `${input}`

## Phase Goal

Move from one-off strategy reports to a repeatable internal strategy evaluation pipeline.

## Required Product Capabilities

- Strategy inbox.
- Strategy lifecycle states.
- Batch evaluation queue.
- Ranking dashboard.
- Saved source links and attribution.
- Rule clarification backlog.
- Top rejected reasons dashboard.
- Strategy comparison view.

## Required Technical Capabilities

- Background job queue.
- Strategy lifecycle event log.
- Append-only lifecycle events for research-relevant status changes.
- Source metadata model.
- Batch backtest orchestration using the canonical application-owned deterministic EOD engine.
- Scoring model v1.
- Search and filtering across strategies.
- Audit log for lifecycle transitions.
- Basic role model only if team usage is selected.

## Scope Limits

Do not build yet:

- Heavy governance console.
- Enterprise RBAC.
- Multi-tenant billing.
- Public SaaS onboarding.
- Broker execution.

## Ranking Guidance

The first ranking model must be transparent and conservative. Prefer simple dimensions over opaque scoring:

- Rule clarity.
- Data availability.
- Bias risk.
- Cost-adjusted performance.
- Slippage-adjusted net performance.
- Benchmark-relative performance.
- Drawdown behavior.
- Robustness evidence.
- Liquidity/capacity risk.
- Operational simplicity.
- Human review status.

Ranking must never imply guaranteed profitability. It should help prioritize research attention.

## Expected Output

Depending on the user's request, plan or implement a coherent Phase 3 increment. Include:

- Lifecycle state model.
- Batch processing approach.
- Ranking/scoring dimensions.
- UI or API changes.
- Audit behavior.
- Tests or validation steps.

Before finishing, check whether the funnel still respects the internal-first roadmap and whether batch orchestration uses the canonical engine, scoring is explainable, reproducible, cost/slippage-aware, append-only for research-relevant changes, and not overconfident.
