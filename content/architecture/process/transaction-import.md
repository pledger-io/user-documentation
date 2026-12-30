---
title: Transaction import
type: docs
weight: 2
---

See [ADR-006](/architecture/architecture-decision-records/adr-006-shared-transaction-import-pipeline/) for the decision to separate bank collection from shared import processing.

## Sources and jobs

A CSV upload starts one job. A bank connection belongs to a user and can span several links.
Each link maps a provider account to a local account and stores import preferences.
The connection outlives individual jobs. [Setup and recovery](/how-to/your-finances/importing/) use the same import history for both sources.

| Operation under `/v2/api` | Responsibility |
| --- | --- |
| `POST /bank-connections/setup/{remoteBankType}`, `GET /bank-connections/accounts` | Store the owner's credentials and discover masked accounts. |
| `POST /bank-connections` | Save selected links and preferences. |
| `POST /bank-connections/{connectionId}/refresh` | Request collection for a connection. The listener also runs the scheduled sweep for due links. |
| `POST /bank-connections/refresh` | Request processing of staged data across connections. This does not fetch transactions. |
| `GET` and `POST /batch-importer/account-review` | List grouped decisions and save an answer. Filter the list with `jobSlug` to review one job. Reload after saving or receiving a conflict. |
| `DELETE /bank-connections/{connectionId}` | Mark the connection revoked. See [retention and shutdown](/getting-started/installation/configuration/#automatic-bank-imports). |

### Collection and posting

The exporter runs two schedules independently. By default, `application.schedules.importer.openbank.cron` checks
active links every four hours and skips those already collected through today. The adapter reads a date window
from the collection checkpoint, falling back to 90 days ago when no checkpoint exists. Each request spans at most
30 days from its start. Check the actual covered range before filling gaps from CSV.

`application.schedules.importer.import-runs.cron` runs every six hours starting at 01:00.
For each active link with a backlog, the scheduler looks up its configuration. The first pass may only create the
configuration. A later pass creates a job if that configuration has no active job.
A link waiting for review can accumulate more rows while another link proceeds.

The import process writes a transaction snapshot before mapping accounts. For a bank job, staged rows are
marked processed when copied into the snapshot. Neither this marker nor the collection timestamp proves that
transactions have posted. Review previews and posting read the snapshot. Compatible counterparty matches can
resolve tasks across jobs for one owner. A counterparty match alone cannot identify a duplicate payment.

The posting step compares both accounts, amount and transaction date. A similar transaction can flag the new
entry as `POSSIBLE_DUPLICATE` while still creating it. The provider transaction ID is present in the input,
but the posting step does not use it to prevent replay. Reconcile overlapping statements before importing them.

## CSV configuration and job API

The file setup and per-job endpoints remain available alongside grouped review:

- `POST /v2/api/batch-importer-config`, for creating a new import configuration.
- `POST /v2/api/batch-importer`, for creating a new import job.
- `GET /v2/api/batch-importer/{slug}/tasks`, for fetching the active pending task requiring user interaction.
- `POST /v2/api/batch-importer/{slug}/tasks`, for providing the user input required for the task.

### Creating configuration

When calling the `POST /v2/api/batch-importer-config` API operation, the user must provide the following information:

```json
{
  "name": "A logical name",
  "type": "CSVImportProvider",
  "fileCode": "unique-code-returned-by-upload-api-operation"
}
```

Use the configuration name when creating a job. The configuration file and the statement are separate uploads.

More details on this can be found in the [Create batch import configuration](/architecture/api-docs/#tag/batch-importer/operation/createConfiguration).

### Creating the import job

When calling the `POST /v2/api/batch-importer` API operation, the user must provide the following information:

```json
{
  "configuration": "A logical name",
  "fileToken": "file-code-for-the-csv-statement"
}
```

More details on this can be found in the [Create batch import job](/architecture/api-docs/#tag/batch-importer/operation/createJob).

### Review and configuration tasks

`GET /v2/api/batch-importer/{slug}/tasks` returns an array. For CSV setup, keep the supplied
`importerConfiguration` in the task variables and confirm `accountId`, `applyRules` and `generateAccounts`.
To complete a task, post its returned `id` as `name` alongside the updated `variables` to the same URL.
Examples and masked identifiers are for display only.

For grouped account review, submit one original task reference from the decision to
`POST /v2/api/batch-importer/account-review` with the selected counterparty account.

```json
{
  "jobSlug": "import-job-slug",
  "taskId": "task-id-from-the-decision",
  "accountId": 42
}
```

A successful save returns HTTP 204. Reload the queue to see which other jobs still need answers.
If another session already resolved the task, refresh before submitting another decision.

## The business process

The diagram shows the shared processing steps after setup.
This diagram only contains those phases that do not require user interaction.

{{< plantuml >}}
@startuml
title Run an import job
start

:Load pending import jobs;
if (open tasks) then (no)
  :Start process step;
  switch (internal state)
    case (ACCOUNT_MAPPING)
       :Read or create transaction snapshot;
       repeat :until all accounts are mapped;
         :Lookup account in system;
         :Store in internal state;
       repeat while (more account names)
       if (account mapping empty) then (yes)
         :Set state to
         CONFIGURATION;
       elseif (missing mapping) then (yes)
         :Create user task to
          add account mapping;
         :Store in internal state;
       else (no)
         :Set state to
         IMPORT;
       endif; 
    case (IMPORT)
       :Read transactions from snapshot;
       repeat :until all transactions are imported;
         :Import transaction;
         :Link to import job;
         if (should apply rules) then (yes)
           :Apply rules;
         endif;
       repeat while (more transactions)
       :Set state to
       COMPLETED;
  endswitch

endif

stop
@enduml
{{< /plantuml >}}
