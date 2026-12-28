# Basic usage

Myddleware copies data from an application (the **source**) to another one (the **target**). This page shows how to connect your applications, create a first rule and follow its transfers.

| Term | Meaning |
|------|---------|
| Connector | The access to one of your applications: its address and its credentials |
| Rule | What to copy: from which module, to which module, and which fields |
| Document | One record sent by a rule, with its data, its status and its history |
| Task | One execution of Myddleware, which can create many documents |

## Connectors

### Create a connector

1. Click on **Connectors > Create Connector**.

   ![Create connector button](images/basic_usage/connector/create_connector_button.png)

2. Select the application and fill in its credentials. To find them, see [Connector credentials](connectors_credentials.md).
3. Click on **Test**. If the connection fails, the reason is displayed.

   ![Failed connection](images/basic_usage/connector/create_connector_failure.png)

   ![Successful connection](images/basic_usage/connector/create_connector_success.png)

4. Save the connector.

You can create several connectors for the same application, for example one for each of your shops.

### Edit or delete a connector

Click on **Connectors > Connectors**, then on the icons at the end of the line. After you change credentials, test the connection before you save.

![List of the connectors](images/basic_usage/connector/connectors_list.png)

## Create a rule

A rule needs two connectors: one for the source and one for the target. Our example sends the users of Moodle to the contacts of SuiteCRM.

Click on **Rules > Create Rule**. All the sections are on the same page.

?> For common cases, a [rule template](#rule-templates) can create several rules for you.

### Name

Give the rule a name and, if you want, a description. A green check mark shows that the name is available.

![Name and description of the rule](images/basic_usage/rule/rule_name.PNG)

### Connectors and modules

Select the application, the connector and the module, for the source and for the target. The module is the type of record to read or to send: users, contacts, orders...

![Source and target of the rule](images/basic_usage/rule/rule2.PNG)

!> You can't change the connectors and the modules once the rule is created.

### Fields

For each target field to fill, select the field on the left and one or more source fields on the right. The mandatory fields of the target application are marked with a star. You don't have to map the others.

![Field mapping](images/basic_usage/rule/create_rule_moodle_email_fields.png)

To send a value that is different from the source, add a formula: click on the icon `</>`. For example, SuiteCRM expects the full name in one field, but Moodle has two:

```
{firstname} ~ " " ~ {lastname}
```

![Formula editor](images/basic_usage/rule/rule_required_field.png)

All the possibilities are described in [Formulas](formulas.md).

### Filters

By default, the rule sends all the records it reads. To send only some of them, see [Filters](advanced_usage.md?id=filters).

### Simulate

Click on **Simulation** to see what the rule would send, without sending anything:

- **Simple simulation** uses a record chosen by Myddleware;
- **Manual simulation** uses the record whose ID you enter.

![Simulation with the record 67](images/basic_usage/rule/rule6.PNG)

### Synchronisation options

**Synchronization type** defines which records are read:

| Type | Records |
|------|---------|
| Create and update data | New and modified records. This is the most common choice. |
| Create data only | New records only |
| Update data only | Modified records only |
| Retrieving existing data only | Nothing is created or modified: Myddleware only links the records that already exist in both applications |

![Synchronisation types](images/basic_usage/rule/rule_sync_type.png)

**Fields to avoid duplicates**: before it creates a record, Myddleware searches for the same value in the target application. If it finds a record, it updates it. In our example, the email avoids creating the same contact twice.

![Field to avoid duplicates](images/basic_usage/rule/rule_confirm_duplicate_email.png)

!> The field used to avoid duplicates must be mapped in the rule.

Click on **Save** to create the rule.

## Run a rule

### 1. Choose the starting date

Open the rule and click on the **Parameters** tab.

![Parameters of the rule](images/basic_usage/rule/rule_params_default.png)

| Parameter | Description |
|-----------|-------------|
| Reference | Myddleware reads the records created or modified **after** this date, then updates it after each run. To send existing data, choose a date in the past. |
| Limit | The maximum number of records read each time. 100 by default. |
| Data deletion | How long the content of the documents is kept. See [Clearing old data](cron_jobs.md?id=clearing-old-data). |

Click on **Simulate documents** to see how many records would be read. This number can't be higher than the limit of the rule.

![Estimated number of documents](images/basic_usage/rule/rule_params_simulation_number.png)

!> Click on **Save** after you choose the reference date. Otherwise, the rule starts from now and reads nothing.

### 2. Run it

Click on **Run the rule**. The page of the task is displayed: click on **Refresh** to follow it, or on **Stop task** to interrupt it.

![Task in progress](images/basic_usage/rule/task_running.png)

### 3. Make it automatic

Once you are satisfied with the result, turn on **Enabling the automatic synchronisation** on the page of the rule. The [scheduled task](cron_jobs.md) then runs it with all the other active rules.

## Manage a rule

Click on **Rules > Rules**, then on the name of the rule.

![Page of a rule](images/basic_usage/rule/rule_detail_super_admin.png)

The **Overview** tab displays the ID of the rule, its options and its connectors. The other tabs display its field mapping, its filters and its parameters.

| Button | Action |
|--------|--------|
| Run the rule | Runs the rule now, even if it isn't active |
| Run the rule by id | Sends one or several records, from their ID in the source application |
| Edit the rule | Changes the fields, the formulas, the filters and the options |
| Display the documents | Lists the transfers of this rule |
| Duplicate | Creates a copy of the rule |
| Delete the rule | Deletes the rule. Its documents must be deleted first. |
| Cancel documents | Cancels all the documents that haven't been sent (super admin) |
| Delete documents | Deletes all the documents of the rule (super admin) |

## Documents

Each record sent by a rule is a document. Click on **Rules > Documents** to see them all, or on **Display the documents** from a rule.

### Read a document

Click on the ID of a document to open it.

![Page of a document](images/basic_usage/rule/document_detail.png)

- **Source**: the data read from the source application;
- **Target**: the data sent, after the formulas;
- **History**: the data that was in the target application before. The modified values are highlighted.

### Statuses and types

The **global status** tells you if you have something to do:

| Global status | Meaning | Detailed status |
|---------------|---------|-----------------|
| Open | The document is being processed | `New`, `Filter_OK`, `Predecessor_OK`, `Transformed`, `Ready_to_send` |
| Close | The record has been sent or found | `Send`, `Found` |
| Cancel | Nothing to send: the record is filtered, identical in the target, or cancelled | `Filter`, `No_send`, `Cancel` |
| Error | The document needs your attention | See below |

| Error status | Usual cause |
|--------------|-------------|
| `Create_KO`, `Filter_KO` | The document or its filters couldn't be processed |
| `Predecessor_KO` | A previous document of the same record hasn't been sent yet |
| `Error_transformed` | A formula failed, or a related record wasn't found by a `lookup` |
| `Error_checking` | The target application couldn't be read before sending |
| `Error_sending` | The target application refused the data |
| `Not_found` | The record to retrieve doesn't exist in the target application |

The **type** is what the document does in the target application: `C` (create), `U` (update), `D` (delete) or `S` (search).

### Correct an error

1. Open the document and read the message in the logs, at the bottom of the page.
2. Correct the data in the **source application**: the rule reads the record again. If you can't, click on a value in the **Target** column, then on the pen, to change it in this document only.
3. Click on **Reload** to send the document again, or on **Cancel** if you don't want to send it.

![Correct a value in a document](images/basic_usage/document/document_tweak_data_transfer_error.png)

If the target application was only unavailable, there is nothing to correct: the [scheduled task](cron_jobs.md?id=reloading-errors) reloads the errors.

To process several documents, select them in the list, then click on **Reload documents** or **Cancel documents**.

![Reload or cancel several documents](images/basic_usage/document/documents_list_cancel_rerun_documents_in_error_buttons.png)

### Search and export

You can filter the list by rule, status, type, content of the data, creation date, and ID in the source or target application. The filters are kept while you navigate.

![Document filters](images/basic_usage/document/document_filter.png)

If a search takes too long, Myddleware stops it: add filters to make it more precise. An administrator can change this limit in the [system settings](admin_tasks.md?id=system-settings).

To export documents, select them and click on **Export CSV**. The separator, the date format and the charset are those of your [preferences](admin_tasks.md?id=your-account).

## Tasks

Click on **Tasks > List** to see each execution of Myddleware, with the number of documents sent, open, cancelled and in error.

![List of the tasks](images/basic_usage/rule/tasks_list.png)

## Rule templates

A template creates several related rules at once, with their fields, filters and formulas.

1. Click on **Rules > Create Rule** and turn on **Use a Template**.
2. Enter a name and select the connectors.
3. Choose a template from the list and click on **Use this template**.

The list only contains the templates available for these two applications.

![Rule templates](images/basic_usage/rule/rule_templates.png)

## Next steps

- [Schedule the synchronisation](cron_jobs.md)
- [Transform the data with formulas](formulas.md)
- [Link the data of several rules, use filters, workflows and webhooks](advanced_usage.md)
