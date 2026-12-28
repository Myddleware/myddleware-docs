# Upgrade to Myddleware 4.5

This page explains how to upgrade to version 4.5 **from any version since 3.1**, without installing the versions in between. If you still use Myddleware 2 or 3.0, read [Older versions](#older-versions) first.

!> Don't start with `php bin/console myddleware:upgrade`. This command runs the code of the version you have **now**, which can't handle the changes of 4.5. Update the files first, as described below.

## Find your path

Your version is the value of `MYDDLEWARE_VERSION` in the `.env` file of your Myddleware directory:

```bash
grep MYDDLEWARE_VERSION .env
```

Everyone follows the same steps, but some of them only apply to older versions:

| Step | From 3.1 – 3.3 | From 4.0 | From 4.1 – 4.3 | From 4.4 |
|------|:---:|:---:|:---:|:---:|
| [1. Prepare](#_1-prepare) | ✔ | ✔ | ✔ | ✔ |
| [2. Update the server](#_2-update-the-server) (PHP 8.4) | ✔ | ✔ | ✔ | already done |
| [3. Update the files](#_3-update-the-files) | ✔ | ✔ | ✔ | ✔ |
| [4. Update the database settings](#_4-update-the-database-settings) | ✔ | – | – | – |
| [5a. Convert the relationships](#_5a-convert-the-relationships) | ✔ | ✔ | check | check |
| [5b. Fix the cron tables](#_5b-fix-the-cron-tables) | ✔ | ✔ | check | check |
| [5c. Align the collation](#_5c-align-the-collation) | ✔ | – | – | – |
| [6. Check the formulas](#_6-check-the-formulas) | ✔ | ✔ | ✔ | ✔ |
| [7. Run the upgrade](#_7-run-the-upgrade) | ✔ | ✔ | ✔ | ✔ |
| [8. Check and restart](#_8-check-and-restart) | ✔ | ✔ | ✔ | ✔ |

"Check" means that a query tells you whether you need the step.

This procedure has been tested on MySQL 8.4 from versions 3.1.8, 3.3.4, 4.0.3, 4.2.4, 4.3.1-6, 4.3.2-3 and 4.4.0-1.

## Before you start

Three changes can affect your existing rules. Look at them before you plan the upgrade.

**Some connectors are no longer included.** If you come from version 3, these connectors are not part of the standard version anymore: Cirrus Shield, Facebook, Mautic, RingCentral, Sage CRM, SAP, SAP CRM, WooCommerce, WooCommerce Event Manager and WordPress. Rules that use them stop working after the upgrade. [Contact us](https://www.myddleware.com/#contact) before you upgrade if you need one of them.

To list the applications used by your active rules:

```sql
SELECT DISTINCT solution.name
FROM rule
INNER JOIN connector ON connector.id IN (rule.conn_id_source, rule.conn_id_target)
INNER JOIN solution ON solution.id = connector.sol_id
WHERE rule.deleted = 0 AND rule.active = 1;
```

**Relationships are replaced by formulas.** The upgrade refuses to start while a rule still uses the old *Relationships* tab. Step 5a converts them.

**Formulas are no longer executed as PHP code.** Most of them are converted automatically. Step 6 lists the ones you have to rewrite.

## 1. Prepare

1. **Try the upgrade on a copy first**, with a copy of your database. The duration depends mainly on the size of the tables `document` and `documentdata`, which are rebuilt. To reduce it, you can [clear old data](cron_jobs.md?id=clearing-old-data) beforehand.

2. **Stop the scheduled tasks**: comment out the Myddleware lines in your crontab, or disable the tasks in the Windows Task Scheduler.

3. **Check that no task is running.** This query must return no row:

   ```sql
   SELECT id, param, begin FROM job WHERE status = 'Start';
   ```

   If a task is really running, wait until it ends. If it was interrupted, stop it from its page in **Tasks**.

4. **Back up the database and the files.** The changes made to the database can't be undone: the backup is the only way back.

   ```bash
   mysqldump --single-transaction -u <user> -p <database> > myddleware_backup.sql
   cp -a /var/www/html/myddleware /var/www/html/myddleware_backup
   ```

!> Keep the value of `APP_SECRET` (in `.env.local`, or in `.env` if it isn't in `.env.local`). The passwords of your connectors are encrypted with it. With another value, Myddleware can't read them anymore.

## 2. Update the server

| Software | Version required by Myddleware 4.5 |
|----------|------------------------------------|
| PHP | **8.4 or above** |
| MySQL | 8.4 or above |
| Node.js | 20 or above |
| Composer | 2.x |
| Yarn | 1.22 |

See the [requirements](requirements.md) for the PHP extensions.

PHP is used by the web server **and** by the command line, and they can be different versions. Check both:

```bash
php -v
```

If several versions are installed, use the full path in all the commands of this page, for example `/usr/bin/php8.4 bin/console ...`.

?> Myddleware before 4.4 doesn't support PHP 8.4 officially. Change the version of PHP during the maintenance window, once the scheduled tasks are stopped.

## 3. Update the files

Choose the tab that matches how Myddleware is installed. If there is a `.git` directory in your Myddleware directory, it is installed with Git.

<!-- tabs:start -->

#### **Installed with Git**

From the Myddleware directory:

```bash
git status
git pull origin main
```

`git status` shows the standard files that you have modified. If `git pull` refuses to overwrite them, save your changes elsewhere, restore the original files with `git checkout -- <file>`, then pull again. See [Custom code](dev_guide.md?id=custom-code) to keep your changes safe in the next upgrades.

If your instance follows another branch, pull that one instead of `main`. The upgrade command uses the branch saved in the database, so both must be the same:

```sql
SELECT value FROM config WHERE name = 'git_branch';
```

#### **Installed from a zip archive**

Install the new version in a **new directory**. Don't copy it over the old one: files removed since your version would stay and could break Myddleware.

```bash
cd /var/www/html
mv myddleware myddleware_old
git clone https://github.com/Myddleware/myddleware.git myddleware
```

Then copy what belongs to your instance, if it exists:

```bash
cp myddleware_old/.env.local myddleware/
cp -r myddleware_old/config/jwt myddleware/config/
cp -r myddleware_old/src/Custom myddleware/src/
cp -r myddleware_old/src/Premium myddleware/src/
cp -r myddleware_old/src/localfiles myddleware/src/
```

If `APP_SECRET` isn't in `.env.local`, copy its value from the old `.env` file.

Your next upgrades will only need `git pull`.

<!-- tabs:end -->

Then install the PHP libraries and delete the cache, which was built by the old version:

```bash
composer install --ignore-platform-reqs
rm -rf var/cache/*
```

?> The option `--ignore-platform-reqs` is required, even with the right version of PHP. On Windows, delete the content of the directory `var\cache` by hand.

## 4. Update the database settings

**Only from version 3.x.** Myddleware used to read the connection to the database in `DATABASE_URL`. It now uses five separate variables. Without them, you get the error `Access denied for user ''@'localhost'`.

Open `.env.local` and find the line `DATABASE_URL`:

```env
DATABASE_URL="mysql://myuser:mypassword@127.0.0.1:3306/mydatabase?serverVersion=5.7"
```

Add these lines, with the same values:

```env
DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
DATABASE_NAME=mydatabase
DATABASE_USER=myuser
DATABASE_PASSWORD='mypassword'
```

In `DATABASE_URL`, special characters are encoded (for example `%40` for `@`). Write the real characters in `DATABASE_PASSWORD`, between single quotes.

## 5. Prepare the database

Run these queries on the Myddleware database, with your usual tool (command line, phpMyAdmin, HeidiSQL...).

### 5a. Convert the relationships

Count the relationships that still exist:

```sql
SELECT COUNT(*) FROM rulerelationship WHERE deleted = 0;
```

If the result is 0, go to the next step. Otherwise, display them with the formula that replaces each one:

```sql
SELECT rule.name, rule.deleted AS rule_deleted, r.field_name_target, r.parent,
       CONCAT('lookup({', r.field_name_source, '}, "', r.field_id, '", ', r.errorEmpty, ', ', r.errorMissing, ')') AS formula
FROM rulerelationship r
INNER JOIN rule ON rule.id = r.rule_id
WHERE r.deleted = 0;
```

The [`lookup` function](formulas.md?id=lookup) does the same as a relationship: it finds the ID of a record sent by another rule.

These two queries create the formulas, then disable the relationships:

```sql
INSERT INTO rulefield (rule_id, target_field_name, source_field_name, formula)
SELECT rule_id, field_name_target, field_name_source,
       CONCAT('lookup({', field_name_source, '}, "', field_id, '", ', errorEmpty, ', ', errorMissing, ')')
FROM rulerelationship
WHERE deleted = 0 AND (parent IS NULL OR parent = 0);

UPDATE rulerelationship SET deleted = 1
WHERE deleted = 0 AND (parent IS NULL OR parent = 0);
```

!> Run them only once: a second `INSERT` before the `UPDATE` would create the fields twice.

**Parent relationships** (`parent = 1`) have no automatic equivalent. They link a rule to a child rule, for example an order and its lines. Write down how these rules work, then disable the relationships so the upgrade can start:

```sql
UPDATE rulerelationship SET deleted = 1 WHERE deleted = 0;
```

After the upgrade, rebuild this link before you activate the rules again, for example with a [`generateDocument` workflow action](advanced_usage.md?id=actions).

### 5b. Fix the cron tables

The type of an ID changed in version 4.1. Check yours:

```sql
SELECT COLUMN_TYPE FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'cron_job' AND COLUMN_NAME = 'id';
```

If the result is `bigint` or `bigint unsigned`, remove this foreign key. The upgrade creates it again, and your scheduled tasks are kept:

```sql
ALTER TABLE cron_job_result DROP FOREIGN KEY FK_2CD346EE79099ED8;
```

If the result is `int unsigned`, there is nothing to do.

### 5c. Align the collation

**Only from version 3.x.** Your tables use the collation `utf8mb3_unicode_ci`, and the new ones use `utf8mb3_general_ci`. MySQL refuses to link tables with different collations.

This query doesn't change anything. It generates one `ALTER TABLE` line per table to convert:

```sql
SELECT CONCAT('ALTER TABLE `', TABLE_NAME, '` CONVERT TO CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci;')
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_COLLATION IN ('utf8mb3_unicode_ci', 'utf8_unicode_ci');
```

Copy the generated lines and run them **in the same session**, between these two lines:

```sql
SET FOREIGN_KEY_CHECKS = 0;
-- paste the generated ALTER TABLE lines here
SET FOREIGN_KEY_CHECKS = 1;
```

## 6. Check the formulas

Formulas and workflow conditions now use a [dedicated language](formulas.md) instead of PHP. This command shows what the upgrade will change, without changing anything:

```bash
php bin/console myddleware:convert-formulas --dry-run
```

| Status | Meaning |
|--------|---------|
| Identical | The formula works as it is. Only displayed with the option `--all`. |
| `CONVERTED` | The upgrade rewrites the formula. |
| `MANUAL` | The formula can't be converted. **Its documents will be in error until you rewrite it.** |

Write down the `MANUAL` formulas: you will correct them after the upgrade. The two usual causes are:

- **A variable assigned inside an expression**, usually to read a record:

  ```
  Before: ($data = json_decode(getRecord("6", "Accounts", "name", {account_id}))) ? $data->name : ""
  After:  getRecord("6", "Accounts", "name", {account_id})?.name ?? ""
  ```

- **A function that isn't allowed**, because it gives access to the files, the system or the network. If it is your own PHP function, add its name to `formula_extra_functions` in `config/services.yaml` now, before the upgrade:

  ```yaml
  parameters:
    formula_extra_functions: ['myCustomFunction']
  ```

  Myddleware doesn't check these functions. Never add one that gives access to files, to the system or to callbacks.

## 7. Run the upgrade

```bash
php bin/console myddleware:upgrade
```

The command updates the files and the libraries, converts the data, updates the database, rebuilds the cache and builds the interface. Converting big tables can take a long time: **don't interrupt it**.

It must end with:

```
Myddleware has been successfully updated from version ... to ...
```

The two versions can be identical, because the files were already updated in step 3.

If you get an error, see [Troubleshooting](#troubleshooting). Once the cause is fixed, you can run the command again: what is already converted is skipped.

<details>
<summary>Run each step yourself instead of the command</summary>

If you can't use `myddleware:upgrade`, for example because the server has no access to GitHub, run these commands in this order:

```bash
php bin/console doctrine:migrations:migrate --no-interaction --allow-no-migration
php bin/console doctrine:schema:update --force
php bin/console doctrine:fixtures:load --append
rm -rf var/cache/*
yarn install
yarn build
```

The migrations must run before the schema update: they convert the data that MySQL can't convert on its own.

</details>

## 8. Check and restart

1. If you converted relationships in step 5a, recalculate the order of the rules:

   ```bash
   php bin/console myddleware:orderrules
   ```

2. Check that the web server can write in `var/`. The commands you ran may have created files that belong to another user:

   ```bash
   chown -R www-data:www-data var
   ```

3. Log in, and test each connector from its page with the **Test** button.
4. Rewrite the `MANUAL` formulas. The editor refuses an invalid formula and explains why.
5. Open your main rules and run a **Simulation**.
6. From version 3 or 4.0: configure the emails again in **Settings > SMTP Management**, and send a test mail. `MAILER_URL` is replaced by `MAILER_DSN`.
7. Run one rule by hand and check its documents.
8. Restart the scheduled tasks. Check the path of PHP in your crontab if you installed a new version.

If you use the API, note that `/api/statistics` doesn't exist anymore. See the [API page](api.md).

## Troubleshooting

| Message | Cause and solution |
|---------|--------------------|
| `Access denied for user ''@'localhost'` | The variables `DATABASE_*` are missing in `.env.local`. See [step 4](#_4-update-the-database-settings). |
| `Impossible de procéder à l'upgrade : ... relation(s) active(s)` | Some relationships still exist, maybe in deleted rules. See [step 5a](#_5a-convert-the-relationships). |
| `Referencing column 'cron_job_id' and referenced column 'id' ... are incompatible` | See [step 5b](#_5b-fix-the-cron-tables), then run the upgrade again. |
| `Referencing column 'rule_id' and referenced column 'id' ... are incompatible` | See [step 5c](#_5c-align-the-collation), then run the upgrade again. |
| `Class "App\Manager\Application" not found` | You ran the upgrade command of version 4.4.0-1 before updating the files. Delete the cache, close the failed task (see below) and run the upgrade again. |
| `Unknown column 'job_lock'` | This is a consequence of another error displayed above it. Fix that one first. |
| `Your lock file does not contain a compatible set of packages` | Add `--ignore-platform-reqs` to `composer install`. |
| Another task is running | A failed upgrade left its task open. Close it (see below). |
| `The MAC is invalid`, or empty connector parameters | `APP_SECRET` has changed. Put the old value back in `.env.local`. |
| The interface has no style | Run `yarn install`, then `yarn build`. |

To close the task of a failed upgrade:

```sql
UPDATE job SET status = 'End', end = NOW() WHERE status = 'Start' AND param = 'upgrade';
```

The details of an error are in `var/log/prod.log`.

## Go back to the previous version

Restore **both** the database and the files from the backup of step 1, then switch back to your previous version of PHP. The old version can't read an upgraded database.

If only the formulas are a problem, you don't need to go back. The previous formulas are saved in the table `formula_backup`, and this command restores them:

```bash
php bin/console myddleware:convert-formulas --restore
```

Formulas modified since the upgrade are not restored.

## Upgrade with Docker

The database is kept in a Docker volume, but the container of Myddleware is replaced. Save its configuration first, from the Myddleware directory:

```bash
docker compose cp myddleware:/var/www/html/.env.local .env.local
docker compose exec mysql sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" myddleware' > myddleware_backup.sql
git pull origin main
```

Follow steps [4](#_4-update-the-database-settings) and [5](#_5-prepare-the-database), then rebuild the container and update the database:

```bash
docker compose up -d --build myddleware
docker compose exec myddleware php bin/console myddleware:convert-formulas --dry-run
docker compose exec myddleware php bin/console doctrine:migrations:migrate --no-interaction --allow-no-migration
docker compose exec myddleware php bin/console doctrine:schema:update --force
docker compose exec myddleware php bin/console doctrine:fixtures:load --append --no-interaction
```

Finish with [step 8](#_8-check-and-restart).

## Older versions

**Myddleware 3.0**: this procedure hasn't been tested from 3.0. Upgrade to the last 3.3 version first (`git checkout v3.3.4`), then follow this page.

**Myddleware 2**: the structure of the application was different, so there is no direct upgrade. You can either:

- install Myddleware 4.5 from scratch and create your rules again. This is the best choice if you have few rules;
- upgrade to version 3.3 first, then follow this page. [Contact us](https://www.myddleware.com/#contact) if you need help.
