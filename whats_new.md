# What's new in 4.5

To move to this version, follow the [upgrade guide](upgrade.md). It covers every version since 3.1.

## Highlights

### A new formula language

Formulas and workflow conditions are no longer executed as PHP code. They use a dedicated language that can't access the files, the system or the network of the server.

- **Your formulas are converted by the upgrade**, and the previous ones are saved.
- **Mistakes are detected when you type**: an invalid formula is refused with the reason, and the closest field name is suggested.
- **Formulas can have several lines**, with variables, `if` / `else` and comments.
- **Most PHP functions are available**, for example `str_replace` and `preg_replace`.
- **New functions**: `isEmpty`, and `generateError` to put a document in error with your own message.

The previous way to concatenate, `{firstname}." ".{lastname}`, still works. The new one is `{firstname} ~ " " ~ {lastname}`. See [Formulas](formulas.md).

### Webhooks

Myddleware can receive events sent by an application, instead of waiting for the next scheduled read. Zoom is the first compatible connector. See [Webhooks](advanced_usage.md?id=webhooks).

### Connectors

- **Zoom** (source): meetings, webinars, participants, invitees and events.
- **Eventbrite**: billing, shipping, work and home addresses of the attendees.
- **Salesforce**: `RecordTypeId` can be used to avoid duplicates on accounts.

### Faster document search

Searches are faster on big databases. A search that takes more than 20 seconds is stopped, and a message asks you to add filters. You can change this limit in the [system settings](admin_tasks.md?id=system-settings).

## Other changes

- **Rule page**: the field mapping is now a table, with the target field, the source fields, the formula and the comment.
- **Documents**: the modification date is replaced by the creation date in the list, the page and the filters.
- **Simulation**: `lookup` returns the ID of the related record, and the error of a formula is displayed.
- **getRecord and getRecords**: when the connection to the application fails, the document is in error. Before, an empty value was sent.
- **Notification email**: the numbers of documents sent, in error, open and cancelled are correct.
- **Upgrade command**: it uses the new code to update the database, is no longer stopped after 60 seconds, and returns an exit code of 1 when it fails.
- **Security**: disabled and deleted users can't log in or use the API, and only administrators can change the system settings.

## If you come from a version before 4.4

Version 4.4 also brought:

- **PHP 8.4** as the minimum version, with Symfony 7;
- the **Eventbrite** connector;
- data stored in JSON in the database, instead of the PHP format.

And before that:

- **4.3**: the *Relationships* tab was removed. The [`lookup` function](formulas.md?id=lookup) replaces it.
- **4.0**: the connection to the database is configured with `DATABASE_HOST`, `DATABASE_NAME`... instead of `DATABASE_URL`, and [some connectors](upgrade.md?id=before-you-start) are no longer included.

The [upgrade guide](upgrade.md) explains what to do for each of these changes.

## For developers

- If you override `DocumentManager::changeFormula()`, it now receives the formula of the rule (`{field}`) and not PHP code (`$field`).
- The method `isVariableRequested()` has been removed.
- A connector can receive webhooks: see the [developer's guide](dev_guide.md?id=webhooks).

The complete list of changes is in the [changelog](https://github.com/Myddleware/myddleware/blob/main/CHANGELOG.md).
