# Decision 0004: Initial Source Format

## Status

Accepted for Phase 1 internal research prototype.

## Decision

Use manual notes as the first supported source format for AI-assisted strategy extraction.

In Phase 1, the user may type or paste strategy text into the application. The system treats this content as user-provided manual notes, even if the user originally copied the idea from Chartink, YouTube, a blog, a PDF, or another source.

The system must not fetch, scrape, crawl, download, transcribe, or parse external links in Phase 1.

## Why This Fits Phase 1

- Manual notes are the simplest and safest input format.
- They keep the first workflow focused on extraction, clarification, signal contracts, backtesting, and reports.
- They avoid premature work on web scraping, video transcripts, PDF parsing, OCR, and source-specific adapters.
- They reduce copyright and terms-of-service risk because the system stores user-provided notes rather than collecting external content.
- They still support the product wedge: paste a strategy idea, let AI draft the rule, then confirm it before testing.

## Product Behavior

The Phase 1 source workflow should be:

1. User creates a strategy idea.
2. User enters manual notes in a text field.
3. User may optionally record a source URL, author/channel, and personal notes for attribution and traceability.
4. LiteLLM extracts a draft structured rule from the manual notes.
5. The user reviews, edits, and confirms the draft before backtesting.

The UI should label the source format as manual notes or user-provided text, not as automated ingestion.

## Technical Requirements

- Add a `MANUAL_NOTES` source type.
- Store the original user-provided text.
- Store optional source metadata separately from the extracted rule.
- Store ingestion method as `USER_PROVIDED_TEXT`.
- Do not implement external link fetching in Phase 1.
- Do not store full copyrighted third-party content unless the user provides it and the storage policy allows it.
- Feed manual notes into the same LiteLLM extraction workflow defined in [Decision 0003](0003-ai-assisted-rule-entry-litellm.md).

## Scope Limits

Do not build in Phase 1:

- Chartink link ingestion.
- YouTube transcript ingestion.
- Blog URL scraping.
- PDF upload and parsing.
- Screenshot OCR.
- Browser automation for strategy collection.
- Automated source collection from social platforms or newsletters.

## Phase 1 Defaults

- Source type: `MANUAL_NOTES`.
- Ingestion method: `USER_PROVIDED_TEXT`.
- Optional metadata: source URL, author/channel, site name, captured timestamp, and user notes.
- Extraction method: LiteLLM draft extraction with human confirmation.

## Future Source Formats

Later phases may add source adapters for:

- Chartink copied rule text.
- Chartink links, if legally and technically acceptable.
- TradingView descriptions.
- YouTube descriptions or transcripts, where legally available.
- Blog/article text.
- PDF text or uploaded PDFs.
- Screenshots with OCR.
- Copied notes from messaging or newsletter sources.

Each new source format should get its own decision record before implementation.

## Follow-Up Decisions

- Decide whether Phase 1 should store optional source URLs for manual notes.
- Decide the first post-Phase-1 source format, likely Chartink copied rule text.
- Define source storage policies for user-provided third-party content.
