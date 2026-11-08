---
title: Business processes modeled
type: docs
weight: 3
description: Technical process flows and runtime behavior in Pledger.io.
---
This section documents the main process flows implemented in Pledger.io.
Each page explains how a process works from a technical perspective, including key steps, components involved, and expected behavior.

## How to read these process docs

Start with [Transaction Import](/architecture/process/transaction-import/) to understand shared process concepts.
Then continue with [Account Reconcile](/architecture/process/account-reconcile/) for accounting correctness and balance validation.

>[!NOTE]
> Older versions of Pledger.io modeled these flows in Camunda BPM.
> Camunda is no longer part of the runtime — see
> [ADR-005](/architecture/architecture-decision-records/adr-005-legacy-camunda-migrations/) —
> processes are now executed by in-process services and schedulers.
