# Advanced usage

This page describes how to filter the data, link several rules, synchronise in both directions, and automate actions. Features marked **Premium** require [Myddleware Premium](https://www.myddleware.com/#contact).

## Filters

A filter limits the records sent by a rule. Open the **Filters** section when you create or edit the rule, select a source field, an operator and a value.

![Filter on the email](images/advanced_usage/rule_filter_email.png)

| Operator | Example of value |
|----------|------------------|
| contains, does not contain | `@example.com` |
| starts with, ends with | `FR` |
| is equal to, is not equal to | `active` |
| is greater than, is less than (or equal to) | `100` |
| is included in, is not included in the table | `FR;BE;CH` (separated by semicolons) |

A record must match **all** the filters to be sent. The documents of the other records have the status `Filter`.

## Link data across rules

Related records, such as an account and its contacts, are sent by several rules. As the IDs are different in each application, the second rule has to find the ID created by the first one. The [`lookup`](formulas.md?id=lookup) function does it:

```
lookup({source field}, "rule ID", error if empty, error if not found)
```

### Example 1: one record creates two records

Each Moodle user must become an account **and** a contact in Salesforce, and the contact must belong to the account.

1. Create a rule *Users to Accounts*. Copy its ID from its page, for example `6b5432f1xxxxx`.
2. Create a rule *Users to Contacts*.
3. In this second rule, map the target field `AccountId` with the source field `id`, and add this formula:

   ```
   lookup({id}, "6b5432f1xxxxx", 0, 1)
   ```

Myddleware takes the ID of the Moodle user, finds the account that the first rule created for this user, and sends the ID of this account.

### Example 2: several records use the same record

Each Moodle enrolment must become a campaign member in Salesforce, linked to the contact of the user. The contacts are sent by the rule `7d8765h3zzzzz`.

In the rule *Enrolments to Campaign Members*, map `ContactId` with `userid` and add this formula:

```
lookup({userid}, "7d8765h3zzzzz", 0, 1)
```

With `1` as the last parameter, the enrolment waits in error until the contact exists. It is sent when the [errors are reloaded](cron_jobs.md?id=reloading-errors).

?> The *Relationships* tab of the previous versions no longer exists. The [upgrade guide](upgrade.md?id=_5a-convert-the-relationships) explains how to convert your relationships.

## Bidirectional rules

To keep two applications identical, create one rule in each direction. For example:

- *Moodle Users to Salesforce Contacts*;
- *Salesforce Contacts to Moodle Users*.

1. Create the first rule.
2. Create the second rule, with the same connectors and modules in the opposite direction.
3. In the options of the second rule, select the first one in **Bidirectional synchronization**.

   ![Select the opposite rule](images/advanced_usage/bidirectional_sync.png)

4. Activate both rules.

When a record is modified in Moodle, the first rule sends it to Salesforce. The second rule then detects this change in Salesforce, but the data is already the same in Moodle: the document is cancelled with the status `No_send`, and the loop stops.

!> Don't map a field that changes at each update, such as the modification date. The two rules would update each other endlessly.

If documents keep being sent when nobody changes the data, compare the **Target** and **History** columns of a document. The highlighted field usually has a different format in the two applications. Correct it with a formula, or remove it from the rule.

## Workflows

**Premium.** A workflow runs actions when a document meets a condition. For example: send an email when an order can't be sent, or generate the contacts of a school once the school is sent.

### Create a workflow

Click on **Rules > Workflows**, then on **Create workflow**.

![Workflow form](images/advanced_usage/create_workflow_form.png)

| Field | Description |
|-------|-------------|
| Rule | The rule whose documents are checked |
| Condition | When the actions must run |
| Order | The position of this workflow if the rule has several ones |
| Active | Turns the workflow on or off |

### Conditions

A condition is written like a [formula](formulas.md), with the fields between braces:

```
{status} == "Error_transformed" && {documentType} == "C"
```

| Field | Content |
|-------|---------|
| `{status}` | The status of the document, such as `Send` or `Error_sending` |
| `{documentType}` | `C`, `U`, `D` or `S` |
| `{attempt}` | The number of attempts |
| `{message}` | The last message of the document |
| `{typeError}` | The type of this message |
| `{source_<field>}` | The value read from the source application, e.g. `{source_email}` |
| `{target_<field>}` | The value to send, after the formulas |
| `{history_<field>}` | The previous value in the target application |

Other examples:

```
str_contains({message}, "Duplicate entry")
{attempt} >= 5 && {status} == "Error_sending"
{target_status} != {history_status}
```

`lookup`, `getRecord` and `getRecords` are not available in a condition.

### Actions

On the page of the workflow, click on **Add Action**.

![Action form](images/advanced_usage/create_workflow_action_form.png)

With **Multiple Runs**, the action can run several times for the same document. Otherwise, it runs only once.

| Action | What it does | Parameters |
|--------|--------------|------------|
| `updateStatus` | Changes the status of the document, for example to cancel it | Status, message |
| `updateType` | Changes the type of the document | Type |
| `generateDocument` | Creates a document in another rule | Rule, and the fields that link the two rules |
| `sendNotification` | Sends an email | Subject, message, recipients separated by semicolons |
| `transformDocument` | Runs the formulas of the document again | – |
| `changeData` | Changes the value of target fields | Fields and values |
| `rerun` | Reloads the document | – |

**Send related records with `generateDocument`.** The rule *Send_School* sends schools, and *Send_Contact* sends contacts. To send the contact of a school as soon as the school is sent:

- condition: `{status} == "Send"`;
- **Generating Rule**: *Send_Contact*;
- **Matching Field from Generating Rule**: the field to search in the module of *Send_Contact*;
- **Matching Field from Current Rule**: the field of the school that contains this value.

![Parameters of generateDocument](images/advanced_usage/workflow_action_generateDocument.png)

**Protect a value with `changeData`.** To send a password when a user is created, but never when it is updated, use the condition `{documentType} == "U"` and replace the value of the password with `mdw_no_send_field`.

![Parameters of changeData](images/advanced_usage/workflow_action_changeData1.png)

## Rule groups

**Premium.** A group gathers related rules, for example all the rules of a project.

1. Click on **Rules > Rule groups**, then on **Create a rule group**.
2. Enter a name and a description, then save.
3. On the page of the group, click on **Add a rule**.

![Page of a rule group](images/advanced_usage/rule_group_detail_with_rules.png)

Only active rules that don't belong to another group are available.

## Variables

**Premium.** A variable stores a value used by several rules, such as the ID of a category. When the value changes, you only have to update it in one place.

1. Click on **Rules > Variables**, then on **Create a new variable**.
2. Enter a name and a value. Myddleware adds the prefix `mdwvar_` to the name.
3. Use it in a formula, between braces: `{mdwvar_category}`.

![Variable used in a formula](images/advanced_usage/call_variable.png)

## Webhooks

By default, Myddleware reads the source application at regular intervals. With a webhook, the application tells Myddleware that something has happened, and only the records concerned are read. In this version, webhooks are available for **Zoom**.

### Configure a webhook

Myddleware must be reachable from the Internet in HTTPS.

1. Create the connector of the application. For Zoom, see [Zoom](connectors_credentials.md?id=zoom).
2. Display the URL of the webhook. Replace the address with the public address of your Myddleware:

   ```bash
   php bin/console myddleware:webhook-url https://myddleware.example.com
   ```

3. Enter this URL in the settings of the application.
4. In the **Parameters** of your rule, set **Read data from webhooks** to **Yes**.
5. Activate the rule.

The events are saved when they arrive. They are processed the next time the rule runs, so the [synchronisation task](cron_jobs.md) is still necessary.

!> The URL contains a secret token: don't publish it. It depends on `APP_SECRET`: if you change this secret, display the new URL and update the application.

### Nothing happens?

- Check that the rule is active, and that its module matches the event.
- Check the delivery history of the webhook in the application.
- Read the file `var/log/prod.log` of Myddleware.
