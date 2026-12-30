---
title: How to import transactions
description: Upload a CSV statement or connect a bank, review unfamiliar accounts and check what posted.
icon: fas file-import
type: docs
weight: 4
---
Open **Transactions → Transaction imports** and choose **Import transactions**.
Use **Upload a CSV file → Choose file** for a one-time statement, older history or an unsupported bank.
CSV works without a provider subscription or bank credentials.
For recurring imports, choose **Connect a bank → Review access and pricing**.

## Connect a bank

[Open-banking.io](https://open-banking.io/en) bills you directly. Its listed monthly price is €3 for one account
plus €1 per additional account. Check current prices and coverage before subscribing.
Selecting fewer accounts in Pledger only limits what you import. Your credentials may allow the server to read
all connected accounts, balances and transactions. Pledger cannot initiate payments.

1. Connect your bank at open-banking.io and approve access with your bank. Never enter your bank password in Pledger.
2. Create an API key at the provider and export the credentials JSON containing the API key and private decryption key.
3. Open Pledger over HTTPS on a server you trust. Choose **I already have access**. Select the JSON file and choose **Upload and find accounts**, or choose **Use saved credentials**.
4. Check the masked numbers and select only the accounts you want. Match each to a different active account you manage in the same currency.
   For example, select Household and leave Savings unchecked to import only Household.
5. Check the first booking date against your last statement. Choose whether to apply [transaction rules](/how-to/advanced/rules/).
   Leave automatic account creation off if you want to review unfamiliar names. Choose **Save and check now**.

> [!WARNING]
> The first check can start 90 days back even if you selected a different date. If this could overlap existing entries, use CSV for now.
>
> Cancel before uploading to leave stored credentials unchanged. Uploading replaces the keys for all your bank links on this server,
> even if you cancel account selection. Keep the export private. If you uploaded the wrong keys, replace them and revoke the unwanted key at the provider.

## Upload a CSV file

### Import configurations

An import configuration contains the settings and column mappings needed to read a CSV file from a specific bank.
Configurations are reusable, so you only have to set up the mapping once per bank or file format.

Ready-made configurations for several banks are maintained in the [importer-configurations](https://github.com/pledger-io/importer-configurations) repository.
You can also create your own configuration while starting an import by clicking `Add new configuration`.

{{< image src="img/how-to/importing/add-configuration.png" caption="Adding a new import configuration" wrapper="col-6 mx-auto" >}}

### Starting an import

1. Select the `Configuration` that matches your bank's CSV format.
2. Upload the CSV file containing your transactions.
3. Click `Next` to start the import.

### Configuring the import

After the file is uploaded, Pledger.io analyzes it and may ask you to confirm the import settings.

{{< image src="img/how-to/importing/import-settings.png" caption="Import settings" >}}

- `Date format`, the format used for dates in the file, for example `yyyyMMdd`.
- `Into account`, your own account the transactions are booked on.
- `CSV field delimiter`, either a comma (`,`) or a semicolon (`;`).
- `Import file has headers`, enable when the first row contains column names instead of a transaction.
- `Automatically create missing accounts`, creates opposing accounts that do not exist yet.
- `Apply configured rules`, runs your [transaction rules](/how-to/advanced/rules/) on the imported transactions.

### Column mappings

Each column in the CSV file is assigned a role, telling Pledger.io what the column contains.

{{< image src="img/how-to/importing/column-mappings.png" caption="Mapping CSV columns to transaction fields" >}}

The available roles are:

- `Transaction date`, the date the transaction took place.
- `Booking date` and `Interest date`, alternative dates recorded by the bank.
- `Name counter account`, the name of the opposing account, for example a shop or employer.
- `Counter account IBAN`, the IBAN or number of the opposing account.
- `Account IBAN`, the IBAN or number of your own account.
- `Amount`, the transaction amount.
- `Custom debit / credit indicator`, a column that tells whether the amount is a debit or credit.
- `Description`, the transaction description.
- `Ignore`, for columns that should not be imported.

## Mapping accounts

Choose **Review all** to work through all imports or **Review** on one history row.
Check the sample transactions, account number and affected count. Select an existing counterparty or create one.
This is the shop or person on the other side of a payment, separate from your own account.

Use **Save and next** to record each answer. **Review later** leaves the remaining decisions in the queue.
One answer can resolve several compatible tasks. Check conflicting account numbers separately, even when names match.
Once all questions are answered, processing continues in the background.

## Reviewing the result

Open a completed row in **Import history** to check totals and individual transactions.

{{< image src="img/how-to/importing/import-detail.png" caption="The result of a completed import" >}}

A possible duplicate can still appear in the ledger. Compare the bank reference and description before treating two entries as the same payment.

A successful bank check means collection ran. Posting can still be waiting for review.
For example, if Tuesday's import is waiting and later checks collect 15, 4 and 7 entries, the 26 queued entries
are separate from Tuesday's review. Finish the review first, then check the next import in history.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Bank access disabled or no matching account | Use CSV or ask the operator about [bank import settings](/getting-started/installation/configuration/#automatic-bank-imports). Check the account currency. |
| Saved connection but the first check failed | Open **Manage sources**. Check provider access, wait for any displayed retry time and use **Check now** once for the whole connection. **Refresh status** only reloads the screen. |
| Transactions queued | Finish outstanding reviews. **Import queued transactions** requests processing across all connections without fetching new data. Check history again after the next run. |
| Access expired | Approve access again at the provider, then choose **Reconnect**. If the keys changed, use **Replace credentials**. Check for gaps against your statement. |
| Missing or overlapping history | Compare posted and queued entries with your statement. Use CSV for uncovered bookings only. Check both accounts for transfers. Matching a shop does not prove two payments are identical. Avoid reimporting a whole period to fix one missing payment. |

## Disconnect a bank

In **Manage sources**, review every linked account and its waiting entries. Finish any imports you want to keep before choosing **Disconnect**.
The action covers the entire connection. Posted transactions stay in Pledger. Check history for work that was already running.
If expired access hides this action, revoke access at the provider and contact your operator.

Cancel billing and revoke access separately at open-banking.io. Ask the operator to remove saved credentials once no other link needs them.
