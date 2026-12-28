# Commands

All the commands start with `php bin/console` and must be run from the Myddleware directory. To see the parameters of a command, add `--help`:

```bash
php bin/console myddleware:synchro --help
```

With `--env=background`, the logs are written in `var/log/background.log`, separately from those of the interface.

Parameters between `<>` are mandatory, and those between `[]` are optional.

## Synchronisation

| Command | Description |
|---------|-------------|
| `myddleware:synchro <rules>` | Runs the rules. `<rules>` is `ALL` or a list of rule IDs separated by commas. |
| `myddleware:readrecord <rule> <field> <values>` | Sends specific records, e.g. `readrecord 5e5e5535564c0 id 12,15` |
| `myddleware:rerunerror <limit> <attempts>` | Reloads the documents in error |
| `myddleware:massaction <action> <type> <ids>` | Processes many documents at once (see below) |
| `myddleware:orderrules` | Calculates the order of the rules again, from their `lookup` formulas |

### Mass actions

```bash
php bin/console myddleware:massaction <action> <type> <ids> [forceAll] [fromStatus] [toStatus]
```

| Parameter | Values |
|-----------|--------|
| `action` | `rerun`, `cancel`, `remove`, `restore`, `changeStatus`, `unlock` or `rerunWorkflow` |
| `type` | `document`, or `rule` to process all the documents of a rule |
| `ids` | IDs of the documents or of the rules, separated by commas |
| `forceAll` | `Y` to include the closed and cancelled documents. By default, only the open documents and those in error are processed. |
| `fromStatus`, `toStatus` | With `changeStatus` only: the current status and the new one |

For example, to cancel all the documents in error or open of a rule:

```bash
php bin/console myddleware:massaction cancel rule 5e5e5535564c0
```

!> With `forceAll`, records already sent can be sent again. Without a field to avoid duplicates, they may be created twice.

## Maintenance

| Command | Description |
|---------|-------------|
| `myddleware:cleardata` | Deletes the old data. See [Clearing old data](cron_jobs.md?id=clearing-old-data). |
| `myddleware:prunedatabase <days>` | Removes the rules and documents deleted in the interface for more than this number of days |
| `myddleware:checkjob [seconds]` | Closes the tasks without activity, after 900 seconds by default |
| `myddleware:notification [type]` | Sends the statistics, or the alerts with `alert` |
| `myddleware:cronrun` | **Premium.** Runs the tasks configured in the interface |

## Users

| Command | Description |
|---------|-------------|
| `myddleware:add-user [username] [password] [email] [--superadmin]` | Creates a user. The missing values are asked. |
| `myddleware:promote-user <email> <role>` | Adds a role: `ROLE_ADMIN` or `ROLE_SUPER_ADMIN` |
| `myddleware:demote-user <email> <role>` | Removes a role |

## Configuration

| Command | Description |
|---------|-------------|
| `myddleware:rotate-secret` | Changes `APP_SECRET` and encrypts the connectors again. See [Change the secret](admin_tasks.md?id=change-the-secret). |
| `myddleware:webhook-url <address>` | Displays the URL of the [webhooks](advanced_usage.md?id=webhooks) |
| `myddleware:loadexternallist <file> <list>` | Loads a CSV file into an internal list |
| `myddleware:generateTemplate <name> <description> <rules>` | Creates a rule template from existing rules |

## Upgrade

| Command | Description |
|---------|-------------|
| `myddleware:upgrade` | Upgrades Myddleware. Read the [upgrade guide](upgrade.md) first. |
| `myddleware:convert-formulas [--dry-run] [--all] [--restore]` | Converts the formulas written before version 4.5. See [Check the formulas](upgrade.md?id=_6-check-the-formulas). |
| `myddleware:convert-json-data` | Converts the old data to JSON. The upgrade does it for you. |
