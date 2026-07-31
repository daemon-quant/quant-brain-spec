---
name: "Phase 5: External Alert Reconciliation"
description: "Use when planning or implementing Phase 5: external alert ingestion, expected-vs-received reconciliation, and drift review."
argument-hint: "Optional focus, such as Chartink, TradingView, alert API, drift classifier, or portability report"
agent: "agent"
---

You are helping plan or implement Phase 5 of Quant Research Brain: External Alert Reconciliation.

Read these first:

- [ROADMAP.md](../../ROADMAP.md)
- [quant-research-brain-master-prompt.txt](../../quant-research-brain-master-prompt.txt)
- [README.md](../../README.md)

User focus, if provided: `${input}`

## Phase Goal

Connect research expectations to external alert systems while keeping Quant Research Brain out of broker execution and live trading.

## Required Product Capabilities

- Deployment readiness checklist.
- Portability report for Chartink, TradingView, or similar tools.
- External alert ingestion.
- Expected-vs-received alert comparison.
- Drift incident view.
- Human review workflow for mismatches.

## Required Technical Capabilities

- External alert API endpoint.
- Reconciliation event model.
- Drift tolerance config.
- Signal recomputation service.
- Alert matching logic.
- Drift severity classifier.
- Audit trail for alert mismatches and human decisions.

## Scope Limits

Do not build:

- Broker order placement.
- Automated execution.
- High-frequency alert handling.
- Guaranteed-profit recommendations.
- Unauthorized scraping or unlicensed data redistribution.

## Reconciliation Guidance

Every alert comparison must identify:

- Expected signal.
- Received external alert.
- Signal contract version.
- Universe version.
- Data snapshot or data source used.
- Tolerance configuration.
- Match status.
- Drift severity.
- Recommended human action.

Drift severity should be conservative and explainable: INFORMATIONAL, WARNING, or CRITICAL.

## Expected Output

Depending on the user's request, plan or implement a coherent Phase 5 increment. Include:

- Alert payload and API design.
- Reconciliation data model.
- Drift tolerance approach.
- Portability checklist.
- Human review flow.
- Tests or validation steps.

Before finishing, check that the design does not drift into live trading, broker execution, or hidden automation.
