# Quant Research Brain Roadmap

This repo should act as the product and technical roadmap for Quant Research Brain.

The master prompt defines the long-term vision. This roadmap turns that vision into phased execution, with explicit scope control, product validation gates, and technical trust foundations.

## Product Thesis

Quant Research Brain should start as an India-aware strategy validation product, not as a full quant operating system.

The strongest first promise is:

> Paste or enter a trading strategy and get a brutally honest research report: clear rules, missing assumptions, realistic Indian costs, bias warnings, benchmark comparison, and a decision on whether the strategy deserves more time.

The first product must answer one question extremely well:

> Should I take this strategy seriously?

## Current Decisions

- Primary user mode: own internal research workflow, not public SaaS in the early phases.
- Deployment mode: self-hosted in the user's AWS account.
- Initial market scope: Indian equity data first.
- Initial asset scope: cash equities first; futures, options, intraday, and tick data are deferred.
- Initial EOD equity data source: Angel One SmartAPI Historical Data for Phase 1 internal research prototype.
- Initial supported universes: Nifty 50 current constituents and user-defined custom watchlists.
- Initial rule-entry mode: AI-assisted extraction from manual notes / user-provided text using LiteLLM, with human confirmation required before backtesting.
- Initial source format: manual notes / user-provided text. No external link fetching, scraping, transcription, PDF parsing, or OCR in Phase 1.
- Initial backtesting approach: narrow deterministic EOD engine with application-owned execution semantics, ledgers, reproducibility snapshots, and report generation.
- Initial rule-expression DSL: small JSON-based DSL for EOD OHLCV rules with SMA, EMA, RSI, ATR, comparisons, logical operators, cross events, holding-period exits, simple stop-loss/target rules, and basic position sizing.
- Initial cost and slippage assumptions: versioned Indian cash-equity delivery cost model with configurable statutory/broker charges and configurable fixed slippage bps per trade.
- Initial artifact policy: research inputs, assumptions, ledgers, and reports are immutable from day one; corrections create new versions.
- Commercial packaging: pricing, billing, public onboarding, and multi-tenant SaaS features are deferred until the internal workflow proves durable.

These decisions make the first product more focused. The early roadmap should optimize for research trust, repeatability, and AWS operability, not for growth, marketing, billing, or broad user onboarding.

## Good Parts To Preserve

- Deterministic signal contracts instead of vague strategy descriptions.
- Explicit universe definitions and historical reproducibility.
- India-specific cost, tax, liquidity, and slippage awareness.
- Bias and data-quality checks as first-class product features.
- Human clarification and arbitration where automation is uncertain.
- Explainable rejection reasons that turn failure into useful guidance.
- Portfolio and drift awareness as later expansion paths.
- Clear non-goals: no broker execution, no guaranteed profit claims, no high-frequency scope.

## Problems To Correct

- The original vision is too broad for an MVP.
- The product language sounds like an institutional platform before proving the core user workflow.
- The technical architecture lists too many modules too early.
- Governance, portfolio optimization, drift, alert reconciliation, and budget enforcement are valuable later, but distracting upfront.
- Trust risk is extreme: wrong data, wrong extraction, or wrong backtests can destroy credibility.
- Rejection is emotionally hard for users; the product must make rejection feel useful, not dismissive.

## Product Principles

- Sell truth, not alpha.
- Make assumptions visible before showing results.
- Prefer a clear rejection over a seductive weak approval.
- Ask the fewest clarification questions needed to make a strategy testable.
- Treat every result as conditional on data, costs, assumptions, and time period.
- Make reports understandable to serious retail traders, not only quants.
- Let the user see what the system understood before trusting any backtest.

## Technical Principles

- Start with a modular monolith, not many services.
- Build deterministic schemas before advanced analytics.
- Version every artifact that affects results: rules, universes, costs, data snapshots, benchmark config, code version, and assumptions.
- Treat research-truth artifacts as append-only; corrections create new versions instead of overwriting history.
- Keep the first engine EOD-only; avoid tick data and live execution scope.
- Own backtest execution semantics in the application; use libraries only for supportive data, validation, numeric, indicator, or charting tasks.
- Keep the Phase 1 DSL small, explicit, versioned, and JSON-based.
- Treat gross, cost impact, slippage impact, and net results as separate report outputs.
- Use one worker queue before distributed orchestration.
- Use PostgreSQL as the system of record; use JSONB only for flexible structured artifacts such as rule expressions and report payloads.
- Store large generated artifacts outside the primary relational model when needed.
- Create golden test datasets early so backtest determinism can be verified.
- Design for self-hosted AWS deployment from the start, but keep local Docker Compose as the development path.
- Avoid multi-tenant complexity until there is a real need to serve external users.

## Phase 0: Roadmap And Validation Foundation

### Goal

Turn the idea into a focused product hypothesis with measurable adoption signals.

### Product Work

- Define the internal research workflow and decision process.
- Choose the internal product promise and report language.
- Define the first report format in plain user language.
- Collect 30 to 50 real strategy examples from the user's current research sources.
- Identify which strategy types are most common and easiest to formalize.
- Decide which internal workflows must be supported first: idea capture, backtest triage, paper-test candidates, or portfolio review.

### Technical Work

- Freeze the initial supported market scope: Indian equities, EOD only.
- Use Nifty 50 current constituents and user-defined custom watchlists as the initial supported universes.
- Design universe storage so additional universes can be added later without changing the backtesting engine.
- Use Angel One SmartAPI Historical Data as the initial EOD equity data source.
- Document Angel One limitations: unadjusted prices, no historical index membership, delisted-stock gaps, API-only ingestion, and no native snapshotting.
- Define the first AWS self-hosted deployment target.
- Define the first signal contract schema using the Phase 1 JSON rule-expression DSL.
- Define the first backtest report schema.
- Define the narrow deterministic EOD engine semantics, ledgers, and reproducibility snapshot requirements.
- Define the first cost and slippage assumptions.
- Define the LiteLLM-backed extraction schema, prompt versioning, and human confirmation workflow.
- Define unsupported-rule and clarification labels for DSL validation.
- Define the day-one immutable artifact list and mutable metadata boundaries.

### Exit Criteria

- Internal workflow and user role are selected.
- One internal product promise is selected.
- At least 30 real example strategies are collected.
- Initial Angel One data-source constraints are understood and documented.
- Initial universe constraints and warnings are understood and documented.
- Initial AI-assisted extraction constraints and LiteLLM configuration are understood and documented.
- Initial backtesting engine semantics and limits are understood and documented.
- Initial rule-expression DSL scope and unsupported-rule handling are understood and documented.
- Initial cost and slippage assumptions are understood and documented.
- Initial immutable artifact policy and correction/versioning behavior are understood and documented.
- First AWS deployment path is selected.
- The team can describe the MVP in one sentence.

### Do Not Build Yet

- Portfolio optimizer.
- Alert reconciliation.
- Drift monitoring.
- Multi-tenant SaaS complexity.
- Billing and pricing infrastructure.
- Advanced governance workflows.
- Broad source scraping.

## Phase 1: Single Strategy Truth Report

### Goal

Deliver the smallest useful product: a user enters one strategy and receives a trustworthy pass, fail, or clarify report.

### Product Work

- AI-assisted manual-notes strategy intake using LiteLLM.
- Strategy clarification workflow.
- Human review and confirmation before backtest.
- Rule preview before testing.
- Verdict categories: REJECT, NEEDS_CLARIFICATION, RESEARCH_ONLY, PAPER_TEST_CANDIDATE.
- Explainable rejection reasons.
- One polished strategy report page.
- Saved strategy registry with status and report history.

### Technical Work

- FastAPI backend.
- React or Next.js frontend.
- PostgreSQL database.
- Local Docker Compose setup.
- AWS self-hosted deployment baseline.
- LiteLLM extraction adapter configured through environment variables.
- Strategy extraction table or artifact model.
- Manual notes source type and source metadata model.
- Strategy intake table.
- Signal contract table.
- JSON rule-expression DSL schema versioning.
- Universe and universe version tables.
- Backtest run table.
- Report artifact table.
- Immutable artifact metadata model for research inputs, assumptions, ledgers, and reports.
- India-specific cash-equity delivery cost model v1.
- Fixed-bps slippage assumption model v1.
- Benchmark comparison against Nifty 50 and relevant universe benchmark.
- Narrow deterministic EOD backtesting engine built around confirmed signal contracts.
- Application-owned execution semantics, cost application, trade ledger, position ledger, signal ledger, cost ledger, reproducibility snapshot, and report generation.
- Basic validation for missing entry, exit, universe, timeframe, and risk assumptions.
- Validation for unsupported indicators, unsupported operators, ambiguous rules, and unsupported rule features.
- Extraction metadata tracking: model, provider, prompt version, timestamp, confidence, and ambiguity flags.
- Source metadata tracking for `MANUAL_NOTES` and `USER_PROVIDED_TEXT` ingestion.

### Exit Criteria

- A user can create a strategy from text.
- The system can generate a draft extraction from manual notes / user-provided text.
- The system can show exactly what rule it understood and what remains ambiguous.
- The system can reject or clarify unsupported DSL features without silent approximation.
- The user can correct missing assumptions.
- The user must confirm the signal contract before backtesting.
- The system can run a deterministic EOD backtest.
- The system can produce signal, trade, position, and cost ledgers.
- The report compares results against at least one benchmark.
- The report includes gross performance, cost impact, slippage impact, net performance, assumption versions, and a clear verdict.
- Research inputs, assumptions, ledgers, and reports are stored as immutable artifacts; corrections create new versions.
- Re-running the same strategy with the same data produces the same result.

### Product Success Signals

- The internal workflow produces more saved strategies after the first report.
- Rejections change research behavior instead of being ignored.
- Reports are reused during later decisions.
- The user asks for batch testing or portfolio comparison because the single-report workflow is useful.

### Do Not Build Yet

- Fully automated extraction from every source type.
- External link fetching, scraping, transcript ingestion, PDF parsing, and OCR.
- Advanced AI strategy generation.
- Backtests from unconfirmed AI output.
- Unsupported or ambiguous rules being silently approximated.
- Intraday, derivatives, liquidity-based slippage, market-impact modeling, or tax optimization.
- Silent in-place overwrites of research-truth artifacts.
- Paper trading engine.
- External alert ingestion.
- Multi-user approval workflows.

## Phase 2: Trustworthy Research Engine

### Goal

Make the backtesting and data foundations credible enough that users can trust repeated reports.

### Product Work

- Add confidence labels to reports.
- Show data-quality warnings in plain language.
- Add assumption comparison: gross result vs cost-adjusted result.
- Add parameter sensitivity summaries.
- Add benchmark and simple baseline explanations.
- Improve rejection guidance with suggested fixes.

### Technical Work

- Data snapshot tracking.
- Angel One raw candle ingestion with source metadata.
- Corporate-action adjustment policy tracking.
- Symbol mapping and trading calendar validation.
- Universe versioning.
- Golden test datasets.
- Backtest determinism tests.
- Cost model versioning.
- Slippage sensitivity tests.
- Baseline strategies: buy-and-hold universe, simple moving-average crossover, simple momentum.
- Bias checklist v1: lookahead, survivorship risk, missing exit, cherry-picked universe, insufficient trades, high turnover.
- Report reproducibility snapshot v1.
- Immutable artifact relationship model and superseded/invalid status labels.

### Exit Criteria

- Every report references data snapshot, universe version, cost model version, slippage assumption version, signal contract version, and immutable artifact IDs.
- The system can explain major data and bias risks.
- The system can distinguish superseded artifacts from current defaults without breaking old reports.
- Golden dataset tests pass consistently.
- Users can understand why a strategy result is high or low confidence.

### Product Success Signals

- Users trust the report enough to use it for go/no-go decisions.
- Users compare multiple strategies inside the product.
- Users request stronger data coverage rather than only more UI features.

### Do Not Build Yet

- Full portfolio allocation.
- Live alert reconciliation.
- Complex regime detection.
- Tax-optimized reporting beyond clearly labeled estimates.

## Phase 3: Strategy Funnel And Ranking

### Goal

Move from one-off reports to a repeatable strategy evaluation workflow.

### Product Work

- Strategy inbox.
- Strategy lifecycle states.
- Batch evaluation queue.
- Ranking dashboard.
- Saved source links and attribution.
- Rule clarification backlog.
- Top rejected reasons dashboard.
- Strategy comparison view.

### Technical Work

- Background job queue.
- Strategy lifecycle event log.
- Source metadata model.
- Batch backtest orchestration.
- Scoring model v1.
- Search and filtering across strategies.
- Audit log for lifecycle transitions.
- Basic role model if team usage is selected.

### Exit Criteria

- A user can manage dozens of strategies.
- Strategies can move through intake, clarification, testing, rejected, and paper-test candidate states.
- The system can rank strategies by transparent score dimensions.
- Lifecycle changes are logged.

### Product Success Signals

- The internal workflow maintains a strategy pipeline inside the product.
- Spreadsheets stop being the primary strategy triage system.
- The next requested capability is team review, portfolio context, or scheduled retesting.

### Do Not Build Yet

- Heavy governance console.
- Enterprise RBAC.
- Multi-tenant billing.

## Phase 4: Portfolio Context And Forward Testing

### Goal

Evaluate whether promising strategies add value beyond standalone backtests.

### Product Work

- Portfolio watchlist.
- Strategy correlation view.
- Marginal portfolio contribution summary.
- Paper trading view.
- Forward-test report with expected vs observed behavior.
- Decay warning language that is easy to understand.

### Technical Work

- Portfolio evaluation model.
- Correlation matrix.
- Aggregate drawdown simulation.
- Capital allocation scenarios.
- Paper trading run model.
- Expected signal ledger.
- Simulated fills and cost assumptions.
- Rolling performance and decay checks.

### Exit Criteria

- A promising strategy can be evaluated against an existing strategy set.
- The system can show whether the strategy improves or worsens portfolio risk.
- Paper trading can track expected signals and simulated outcomes.
- Decay criteria are explicit and versioned.

### Product Success Signals

- Users keep strategies under observation after backtesting.
- Users retire or revise strategies based on forward evidence.
- Users ask for alert-system integration.

### Do Not Build Yet

- Broker execution.
- Automatic capital deployment.
- Complex institutional portfolio optimization.

## Phase 5: External Alert Reconciliation

### Goal

Connect research expectations to external alert systems without becoming an execution platform.

### Product Work

- Deployment readiness checklist.
- Portability report for Chartink, TradingView, or similar tools.
- External alert ingestion.
- Expected-vs-received alert comparison.
- Drift incident view.
- Human review workflow for mismatches.

### Technical Work

- External alert API endpoint.
- Reconciliation event model.
- Drift tolerance config.
- Signal recomputation service.
- Alert matching logic.
- Drift severity classifier.
- Audit trail for alert mismatches and human decisions.

### Exit Criteria

- A strategy marked deployable has a clear portability package.
- The system can receive external alerts.
- The system can compare alerts against expected signals.
- Critical drift moves a strategy into review.

### Product Success Signals

- Users use the product as the research source of truth while alerts run elsewhere.
- Users catch mismatches they would otherwise miss.
- Users request more external platform adapters.

### Do Not Build Yet

- Broker order placement.
- Automated execution.
- High-frequency alert handling.

## Phase 6: Operational Platform Hardening

### Goal

Harden the validated internal product into a reliable AWS-hosted research system.

### Product Work

- Internal workspace management.
- Data entitlement controls.
- Report exports.
- Collaboration and approval flows, if more users join the workflow.
- Admin dashboard.
- Operating runbook.

### Technical Work

- Strong authentication and authorization.
- Single-account AWS isolation.
- Secrets management.
- Immutable audit events for critical actions.
- Storage quotas.
- Compute budget enforcement.
- Observability and incident response.
- Backup and restore procedures.
- Security review.
- Legal and compliance review.

### Exit Criteria

- Platform can support the internal research workflow reliably.
- Data licensing boundaries are enforced.
- User and research data are protected.
- Operational reliability is measurable.

## Recommended Initial Architecture

Use a modular monolith until real scale forces separation.

Initial local components:

- Web app: React or Next.js.
- API: FastAPI.
- Database: PostgreSQL.
- Worker: lightweight background queue.
- Artifacts: local object storage in development.
- Deployment: Docker Compose first.

Initial AWS self-hosted components:

- Containers: app, API, and worker deployed to a single EC2 host with Docker Compose first, or ECS/Fargate if operational simplicity matters more than lowest cost.
- Database: RDS PostgreSQL preferred for managed backups and reliability; containerized PostgreSQL is acceptable only for early experiments.
- Artifacts: S3 bucket for backtest reports, ledgers, charts, and reproducibility snapshots.
- Secrets: AWS Secrets Manager or SSM Parameter Store.
- Scheduling: EventBridge for scheduled jobs when needed.
- Queue: local Redis or lightweight queue first; SQS later if jobs become operationally important.
- Observability: CloudWatch logs and basic alarms.
- Security: private networking where practical, least-privilege IAM, encrypted storage, and restricted inbound access.

Initial backend modules inside one codebase:

- Strategy intake.
- Signal contracts.
- Universe management.
- Data snapshots.
- Backtest runner.
- Cost model.
- Benchmark comparison.
- Report generator.
- Explainable verdict engine.
- Audit events.

Avoid splitting into many services until there are clear scaling, ownership, or deployment reasons.

## Roadmap Decision Gates

### Gate A: Before Phase 1 Build

- Is the internal research workflow clear?
- Are Angel One SmartAPI access, limits, and internal-use constraints understood?
- Are the first strategy types formalizable?
- Is the first report valuable without automation?
- Is the first AWS deployment target selected?

### Gate B: Before Phase 2 Expansion

- Do users trust the first reports?
- Are repeated backtests deterministic?
- Are cost assumptions credible?
- Are users returning with more strategies?

### Gate C: Before Phase 3 Funnel

- Do users have enough strategy volume to need a pipeline?
- Are saved reports and comparison features used?
- Is ranking helpful or misleading at current data quality?

### Gate D: Before Phase 4 Portfolio

- Do users have multiple viable strategies?
- Are standalone reports insufficient for decisions?
- Is portfolio context requested by real users?

### Gate E: Before Phase 5 Reconciliation

- Are users actually deploying alerts externally?
- Which alerting platform matters first?
- Can expected signals be recomputed reliably from the signal contract?

## Open Product Questions

- Is the first internal workflow personal research only, or will another collaborator need access soon?
- Is Angel One SmartAPI confirmed as the Phase 1 data source after a small ingestion spike?
- What source will provide the Phase 1 Nifty 50 current constituent list?
- Should custom watchlists be entered manually, uploaded as CSV, or both?
- Which LLM provider and model should be used first for local development and AWS deployment?
- Which source format should AI-assisted intake support after manual notes: Chartink copied rule text, Chartink links, YouTube descriptions, blogs, or PDFs?
- Should report export be needed in Phase 1, or can it wait until the workflow is proven?

## Open Technical Questions

- What supplemental source will provide corporate actions, symbol changes, historical index constituents, and delisted securities?
- How should Angel One raw API responses be snapshotted, checksummed, and versioned?
- How should universe version hashes be computed?
- Which data manipulation, validation, numeric, indicator, and charting libraries should support the application-owned backtesting engine?
- What exact JSON Schema or Pydantic models should implement the Phase 1 DSL?
- What are the first fill assumptions and default position sizing rules?
- What is the extraction JSON schema returned by the LiteLLM-backed strategy extraction service?
- How should extraction prompt versions be stored and compared across runs?
- How should LLM confidence, ambiguity, and missing-assumption labels be represented?
- How will historical universe membership be reconstructed without future leakage?
- What exact default `slippage_bps` value and brokerage profile should Phase 1 use?
- How will reports expose uncertainty without overwhelming non-quant users?
- How should superseded artifact labels, retention windows, backup policy, and storage lifecycle rules work?

## Near-Term Next Steps

Use [docs/phase-1-readiness-checklist.md](docs/phase-1-readiness-checklist.md) as the working checklist before Phase 1 implementation.

1. Confirm the first internal research workflow.
2. Collect real strategy examples from that workflow.
3. Reduce the master prompt into an MVP product requirements document.
4. Define the first signal contract JSON schema.
5. Define the first report template.
6. Run a small Angel One EOD ingestion spike.
7. Define Phase 1 universe versions for Nifty 50 and custom watchlists.
8. Define the Phase 1 manual-notes source model.
9. Build Phase 1 as a narrow vertical slice.

## Copilot Prompt Files

Workspace prompt files live in [.github/prompts](.github/prompts). Use them from VS Code Chat with `/` or `Chat: Run Prompt...`.

- [Phase 0: Roadmap Validation](.github/prompts/phase-0-roadmap-validation.prompt.md)
- [Phase 1: Single Strategy Truth Report](.github/prompts/phase-1-single-strategy-truth-report.prompt.md)
- [Phase 2: Trustworthy Research Engine](.github/prompts/phase-2-trustworthy-research-engine.prompt.md)
- [Phase 3: Strategy Funnel And Ranking](.github/prompts/phase-3-strategy-funnel-ranking.prompt.md)
- [Phase 4: Portfolio Context And Forward Testing](.github/prompts/phase-4-portfolio-forward-testing.prompt.md)
- [Phase 5: External Alert Reconciliation](.github/prompts/phase-5-alert-reconciliation.prompt.md)
- [Phase 6: Operational Platform Hardening](.github/prompts/phase-6-operational-hardening.prompt.md)
- [Roadmap Consistency Review](.github/prompts/roadmap-consistency-review.prompt.md)
