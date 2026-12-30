---
title: ADR-006 Shared transaction import pipeline for CSV and bank connections
description: Why bank collection runs independently while CSV and bank jobs share snapshots, account review and posting.
type: docs
weight: 6
---
## Status

Accepted

## Context

A CSV statement has a fixed set of rows. A bank connection can supply new transactions every day,
including while the user is deciding how to map a counterparty from an earlier import.
Users may also upload older statements for the same account. They expect a merchant they identified
during a bank import to be recognised on a later CSV upload.

The [in-process import engine](/architecture/architecture-decision-records/adr-005-legacy-camunda-migrations/)
already handles account mapping, transaction creation and rules. The challenge is to keep collecting
new entries without changing the transactions a user is reviewing.

## Decision

1. **Keep source setup separate.** CSV imports use a file and column configuration. Bank imports use
   an optional provider adapter and saved preferences for each linked account. CSV remains available
   without provider credentials.
2. **Separate collection from posting.** The collector stages bank entries by linked account.
   A successful check records collection progress. Only a completed import indicates that the job
   has finished posting.
3. **Run finite jobs.** Allow one active bank import per linked account. While it waits for review,
   keep collecting for that link and let other links proceed. Once the job finishes, the next processing
   run can group the accumulated entries into one follow-up job.
4. **Freeze the input before review.** Each importer supplies normalised transactions to a job snapshot.
   The shared process reads that snapshot for account mapping, previews and posting. Resuming review
   requires neither another provider request nor another CSV parse.
5. **Share counterparty decisions within one user's imports.** Keep task references on the original jobs.
   Group compatible tasks for review and recheck waiting jobs after a match is saved. Keep conflicting
   account identifiers separate, even when the names match. Both sources use the same posting, rule
   and result handling.

## Alternatives considered

- **A separate bank processing pipeline** would duplicate account resolution, rules and results.
  A change to merchant matching would then need to be implemented and tested twice.
- **One continuously growing job per connection** would let new entries change the scope of an open
  review. A decision pending on one account could also delay unrelated accounts.
- **Pausing collection during review** would make the available bank history depend on how quickly
  a user answers a question.

## Consequences

If Tuesday's job needs review and later checks collect 15, 4 and 7 entries, Tuesday's snapshot stays
unchanged. The next job can process all 26 entries together. The interface must distinguish the last
bank check, queued entries and completed imports so users can tell what reached the ledger.

Staging and snapshots require persistent storage. Recovery must preserve unfinished snapshots and
distinguish rows already copied into a job from transactions posted to the ledger.

A counterparty match identifies the other party to a transaction. It cannot establish that two entries
represent the same payment. Duplicate prevention and the provider credential lifecycle require separate
decisions. The current [transaction import process](/architecture/process/transaction-import/) describes
the runtime behaviour and replay limitations.
