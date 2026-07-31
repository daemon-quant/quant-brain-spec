---
name: "Phase 6: Operational Platform Hardening"
description: "Use when planning or implementing Phase 6: AWS operations, security, observability, backups, access control, and runbooks."
argument-hint: "Optional focus, such as AWS deployment, auth, backups, secrets, monitoring, or runbook"
agent: "agent"
---

You are helping plan or implement Phase 6 of Quant Research Brain: Operational Platform Hardening.

Read these first:

- [ROADMAP.md](../../ROADMAP.md)
- [Decision 0008: Day-One Immutable Research Artifacts](../../docs/decisions/0008-day-one-immutable-research-artifacts.md)
- [quant-research-brain-master-prompt.txt](../../quant-research-brain-master-prompt.txt)
- [README.md](../../README.md)

User focus, if provided: `${input}`

## Phase Goal

Harden the validated internal product into a reliable AWS-hosted research system.

## Required Product Capabilities

- Internal workspace management.
- Data entitlement controls.
- Report exports.
- Collaboration and approval flows, if more users join the workflow.
- Admin dashboard.
- Operating runbook.

## Required Technical Capabilities

- Strong authentication and authorization.
- Single-account AWS isolation.
- Secrets management.
- Immutable audit events for critical actions.
- Immutable artifact storage, backup, restore, and retention behavior for research inputs, ledgers, reports, and reproducibility snapshots.
- Storage quotas.
- Compute budget enforcement.
- Observability and incident response.
- Backup and restore procedures.
- Security review.
- Legal and compliance review.

## AWS Baseline

Prefer the simplest reliable AWS shape:

- App/API/worker: EC2 with Docker Compose for early self-hosting, or ECS/Fargate if operational simplicity is worth the extra setup.
- Database: RDS PostgreSQL.
- Artifacts: S3.
- Secrets: AWS Secrets Manager or SSM Parameter Store.
- LLM configuration: LiteLLM model/provider environment variables injected at runtime; no provider API keys in source control.
- Scheduling: EventBridge.
- Queue: local Redis or lightweight queue first; SQS when jobs become operationally important.
- Logs and alarms: CloudWatch.
- Access: least-privilege IAM and restricted inbound access.

## Scope Limits

Do not build unless explicitly requested:

- Public SaaS onboarding.
- Multi-tenant billing.
- Broker execution.
- High-frequency infrastructure.
- Enterprise governance beyond the internal workflow need.

## Expected Output

Depending on the user's request, plan or implement a coherent Phase 6 increment. Include:

- AWS architecture decisions.
- Security and access-control decisions.
- Backup/restore plan.
- Immutable artifact retention and restore plan.
- Observability plan.
- Incident and operations runbook.
- Cost and budget controls.
- Validation steps.

Before finishing, check that hardening work protects research reliability, preserves immutable artifacts, and avoids unnecessary SaaS or enterprise complexity.
