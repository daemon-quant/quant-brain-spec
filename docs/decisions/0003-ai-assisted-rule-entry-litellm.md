# Decision 0003: AI-Assisted Rule Entry With LiteLLM

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Phase 1 will include AI-assisted strategy rule entry from the start.

Use LiteLLM as the LLM provider abstraction so models and providers can be changed through environment variables without changing application code.

AI extraction must be draft-only. A human must review and confirm the extracted signal contract before any backtest can run.

## Why This Fits Phase 1

- The core product promise is stronger when the user can enter messy manual strategy notes and get a structured draft.
- LiteLLM keeps the system provider-neutral across OpenAI, Anthropic, Gemini, local/open-weight models, and other compatible providers.
- Environment-based configuration supports self-hosted AWS deployment and avoids hard-coding provider details.
- Draft-only extraction protects trust: the app can be useful without pretending AI interpretation is always correct.

## Product Behavior

The Phase 1 intake workflow should be:

1. User enters or pastes manual strategy notes.
2. The system stores the original text and source metadata.
3. LiteLLM calls the configured LLM provider.
4. The LLM returns a draft structured extraction.
5. The system shows the draft rule, missing assumptions, ambiguity flags, and confidence notes.
6. User edits or confirms the draft.
7. Only the confirmed signal contract becomes backtestable.

The UI must make it obvious that the AI output is an interpretation, not a verified trading rule.

## Technical Requirements

- Add a strategy extraction service that calls LiteLLM.
- Keep provider/model configuration outside code through environment variables.
- Never store API keys or provider secrets in source control.
- Store original input text separately from extracted rules.
- Store extraction output, model identifier, provider identifier, prompt version, extraction timestamp, and confidence/ambiguity metadata.
- Require human confirmation before creating an approved signal contract.
- Add deterministic validation after AI extraction to catch missing entry, exit, universe, timeframe, parameters, and risk assumptions.

## Environment Configuration

Use environment variables for model and provider selection. Exact names can be refined during implementation, but the application should support this shape:

```text
LITELLM_MODEL=provider/model-name
LITELLM_API_KEY=...
LITELLM_API_BASE=optional-custom-base-url
LITELLM_TIMEOUT_SECONDS=60
LITELLM_MAX_RETRIES=2
```

For AWS self-hosting, secrets should come from AWS Secrets Manager or SSM Parameter Store and be injected into the runtime environment.

For local development, use an uncommitted local environment file if needed.

## Scope Limits

Do not build in Phase 1:

- Fully automated strategy approval.
- Fully automated source scraping across every source type.
- Autonomous AI strategy generation.
- Backtests from unconfirmed AI output.
- Provider-specific business logic outside the LiteLLM adapter.

## Phase 1 Defaults

- Use [Decision 0004: Initial Source Format](0004-initial-source-format-manual-notes.md) for the Phase 1 manual-notes source-format decision.
- Return draft signal contracts in a structured JSON shape.
- Mark unclear rules as `NEEDS_CLARIFICATION`.
- Store every extraction with model/provider/prompt metadata.
- Require explicit human confirmation before backtest.

## Follow-Up Decisions

- Decide the first LLM provider and model for local development.
- Decide the first LLM provider and model for AWS deployment.
- Define the extraction JSON schema.
- Define confidence and ambiguity labels.
- Define prompt versioning for extraction prompts.
