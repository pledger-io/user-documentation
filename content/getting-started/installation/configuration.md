---
title: Configuring your application
description: Tune database, mail, bank import and optional AI settings with environment variables.
icon: fas sliders
thumbnail: img/getting-started/installation/configuration.svg
show_thumbnail: false
type: docs
weight: 4
---
Pledger.io uses environment variables to configure the application.

## General configuration options

| Variable | Description | Default |
| --- | --- | --- |
| `DB_TYPE` | The type of database to use, allowed are `h2` or `mysql` | h2 |
| `MICRONAUT_ENVIRONMENTS` | Comma-separated Micronaut environment profiles, for example `h2,jpa` or `mysql,jpa`. The Docker image normally sets this for you based on `DB_TYPE`. | - |
| `MICRONAUT_APPLICATION_STORAGE_LOCATION` | Directory used for uploaded and generated files. Mount a volume here to keep data across container restarts. | JVM temp directory |

>[!NOTE]
>The backend also ships a PostgreSQL profile (`psql`).
>Advanced setups can activate it directly with `MICRONAUT_ENVIRONMENTS=jpa,psql` instead of using `DB_TYPE`.

## Automatic bank imports

CSV imports need no provider credentials. Leave `OPENBANKING_ENABLED` **unset** for a CSV-only installation.
The server checks whether the property `openbanking.enabled` is present. Setting it to `false` can still load the adapter.

To enable [bank imports](/how-to/your-finances/importing/#connect-a-bank), serve Pledger over HTTPS,
provide persistent private storage, allow outbound HTTPS to open-banking.io and set `OPENBANKING_ENABLED=true`.
Restart the REST service. Each user supplies their own credentials through the web app.
Do not provision a shared provider key. Test with one account and compare the result with a statement before adding others.

### Storage and retention

- The API key and private decryption key are stored together under `MICRONAUT_APPLICATION_STORAGE_LOCATION` in
  `upload/open-banking/<owner>.config`. Restrict access to the service account. Protect the volume and backups with encryption.
  Keep credentials, raw statements and transaction logs out of support tickets.
- The database holds connection settings and staged transactions. Processing marks staged rows as processed.
  A completed import triggers an attempt to delete its working snapshot. There is no guaranteed deletion interval for
  staged rows, import history or saved keys. Include these and any remaining files in your retention and backup policy.
- Back up the database and storage together. Deleting a waiting job's files can prevent review or posting.
  After restoring a backup, check for old credentials and compare import history with the ledger before resuming collection.

### Stop bank imports safely

1. Ask users to finish pending reviews, compare queued counts with posted entries and disconnect each active connection.
   Revoke keys and cancel any subscription separately at the provider. For suspected exposure, revoke the key immediately.
2. Stop the REST service, remove `OPENBANKING_ENABLED` and any other definition of `openbanking.enabled`.
   Removing the adapter stops provider collection. The import scheduler can still process already collected data.
   If no further posting is acceptable, keep the service stopped until outstanding work has been accounted for.
3. Remove an owner's saved file only after confirming that none of their links still require it.
   Disconnect alone leaves this file in place. Apply the same retention policy to backups.
4. Restart the service. Verify that account discovery is disabled and no outbound checks occur. Resume with CSV for dates missing from
   both the ledger and the queue.

## MySQL configuration options

If the database type is set to `mysql` then the following environment variables are used.

| Variable | Description | Default |
| --- | --- | --- |
| `DATABASE_HOST` | The MySQL server host | localhost |
| `DATABASE_PORT` | The MySQL server port | 3306 |
| `DATABASE_SCHEMA` | The MySQL schema to use | fintrack |
| `DATABASE_USER` | The MySQL user for authentication | fintrack |
| `DATABASE_PASSWORD` | The MySQL password for authentication | fintrack |

## Mail configuration options

Mail is disabled by default (a mock mail sender is used).
To enable real mail delivery, activate the `smtp` environment profile, for example
`MICRONAUT_ENVIRONMENTS=h2,jpa,smtp`, and configure the following variables.

| Variable | Description | Default |
| --- | --- | --- |
| `SMTP_HOST` | The SMTP server host | - |
| `SMTP_USER` | The SMTP user for authentication | - |
| `SMTP_PASSWORD` | The SMTP password for authentication | - |

The connection uses port `587` with STARTTLS.

## OpenID configuration options

When you want to enable OpenID connect in Pledger.io you will have to configure the following settings.

| Variable | Description | Default |
| --- | --- | --- |
| `OPENID_URI` | The URI to the certificate location for the Realm in OpenID | - |
| `OPENID_SECRET` | The secret for the client | - |
| `OPENID_AUTHORITY` | The URI to the realm | - |
| `OPENID_CLIENT` | The client identifier | pledger-io |

## Large Language Model options

When either using the docker image `ghcr.io/pledger-io/amd64-embedded-llm` you can configure the following options.
Alternatively you can use the normal image but use [OpenAI](https://platform.openai.com), at the cost of some privacy.

| Variable | Description | Default |
| --- | --- | --- |
| `AI_ENGINE` | The engine to use. Supported are `ollama` and `open-ai` | ollama |
| `AI_MODEL` | The Ollama model to use, only used with AI_ENGINE `ollama` | qwen3:4b |
| `AI_TEMPERATURE` | Controls the creativity of the model, between `0` (predictable) and `1` (creative) | 0.7 |
| `APPLICATION_AI_OLLAMA_URI` | The URI of the Ollama server, only used with AI_ENGINE `ollama` | http://localhost:11434 |
| `OPENAI_TOKEN` | The application token for OpenAI, must be set when AI_ENGINE is `open-ai` | - |
