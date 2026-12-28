# Scheduled tasks

Active rules only run automatically if the server starts Myddleware at regular intervals. This page explains how to configure it, and which tasks to schedule.

## Configure the server

<!-- tabs:start -->

#### **Linux**

Open the crontab of the user of your web server:

```bash
sudo crontab -u www-data -e
```

Add these lines, with the path of your Myddleware:

```bash
# Run all the active rules every 5 minutes
*/5 * * * * cd /var/www/html/myddleware && php bin/console myddleware:synchro ALL --env=background

# Reload the errors: every hour, then once a day for the oldest ones
0 * * * * cd /var/www/html/myddleware && php bin/console myddleware:rerunerror 100 5 --env=background
0 0 * * * cd /var/www/html/myddleware && php bin/console myddleware:rerunerror 100 10 --env=background

# Close the interrupted tasks once a day
0 0 * * * cd /var/www/html/myddleware && php bin/console myddleware:checkjob --env=background
```

#### **Windows**

In the Task Scheduler, create a task that repeats every 5 minutes, with this action:

| Field | Value |
|-------|-------|
| Program | `C:\php\php.exe` |
| Arguments | `bin/console myddleware:synchro ALL --env=background` |
| Start in | `C:\path\to\myddleware` |

Create other tasks in the same way for the commands below.

#### **Docker**

Add the line to the crontab of the **host**:

```bash
*/5 * * * * cd /path/to/myddleware && docker compose exec -T myddleware php bin/console myddleware:synchro ALL --env=background
```

#### **Premium**

With Myddleware Premium, the tasks are managed from the interface. The server only needs one line:

```bash
* * * * * cd /var/www/html/myddleware && php bin/console myddleware:cronrun --env=background
```

Then click on **Crontab** in the administration menu to add, change or disable the tasks.

![List of the scheduled tasks](images/basic_usage/crontan_list.PNG)

The period uses the crontab format: minute, hour, day of the month, month, day of the week. [Crontab guru](https://crontab.guru/) helps you write it.

<!-- tabs:end -->

Check the version of PHP used by the scheduled task: it must be 8.4 or above. If needed, write the full path, for example `/usr/bin/php8.4`.

Without Premium, Myddleware runs one task at a time. If a task is still running when the next one starts, the new one stops.

## Useful tasks

### Synchronisation

```bash
php bin/console myddleware:synchro ALL --env=background
```

Runs all the active rules, in the right order. To run only some of them, replace `ALL` with their IDs, separated by commas.

### Reloading errors

```bash
php bin/console myddleware:rerunerror 100 5 --env=background
```

Reloads the documents in error. The first number is the maximum number of documents to reload. The second one is the maximum number of attempts: documents already tried more than 5 times are ignored.

We recommend two tasks, as in the example above: a frequent one with few attempts, and a daily one with more attempts.

### Notifications

```bash
php bin/console myddleware:notification alert --env=background
php bin/console myddleware:notification ALL --env=background
```

`alert` sends an email when a task is blocked. `ALL` sends statistics: the number of documents sent, open, cancelled and in error. The [emails](admin_tasks.md?id=smtp-management) must be configured.

### Clearing old data

```bash
php bin/console myddleware:cleardata --env=background
```

Reduces the size of the database. This task deletes:

- the content of the documents older than the period chosen in **Data deletion**, in the parameters of each rule. The IDs are kept, because Myddleware needs them to update the records;
- the logs without importance and the tasks without any document, after 7 days.

![Data deletion in the parameters of a rule](images/rule_deleting_data.png)

The rules and documents that you delete in the interface stay in the database. To remove those deleted more than 30 days ago:

```bash
php bin/console myddleware:prunedatabase 30 --env=background
```

### Interrupted tasks

```bash
php bin/console myddleware:checkjob --env=background
```

Closes the tasks without any activity for 15 minutes.

## After a server failure

If the server stops while a task is running, this task stays open and can block the next ones. The task `checkjob` closes it. To do it yourself:

1. Click on **Tasks > List** and look for a task that started before the failure and is still running.
2. Open it and click on **Stop task**.

![Stop a task](images/task_stop.png)

## Nothing runs?

- Run the command by hand, with the user of the crontab: the error is displayed.
- Check that the rules are active, and that their reference date is correct.
- Look for a blocked task in **Tasks > List**.
- Read `var/log/background.log`.
