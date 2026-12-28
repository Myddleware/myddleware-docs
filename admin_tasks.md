# Administration

This page is for the administrators of Myddleware: users, settings, emails and logs. To move to a new version, see the [upgrade guide](upgrade.md).

The administration menu opens from the user icon, in the top right corner.

![Administration menu](images/advanced_usage/admin/admin-button.png)

## Users

### Roles

| Action | User | Admin | Super Admin |
|--------|:----:|:-----:|:-----------:|
| Create, edit and run rules | ✔ | ✔ | ✔ |
| Reload or cancel a document that is open or in error | ✔ | ✔ | ✔ |
| Manage the users | – | ✔ (except super admins) | ✔ |
| Change the display and email settings | – | ✔ | ✔ |
| Cancel a document that is already closed | – | – | ✔ |
| Cancel or delete all the documents of a rule | – | – | ✔ |
| Change the log settings, empty the log file | – | – | ✔ |

### Manage the users

Click on **Users** in the administration menu.

![List of the users](images/basic_usage/user_management/user_list.png)

- **Create User**: enter the name, the email, the password, the roles and the time zone.
- **Edit** (pen): change everything except the password. Users change their own password in [their account](#your-account).
- **Delete** (bin): you can't delete your own account.

A disabled or deleted user can no longer log in or use the API.

### From the command line

These commands are useful if nobody can log in anymore:

```bash
# Create a super admin
php bin/console myddleware:add-user --superadmin

# Add or remove a role
php bin/console myddleware:promote-user user@example.com ROLE_SUPER_ADMIN
php bin/console myddleware:demote-user user@example.com ROLE_SUPER_ADMIN
```

## Your account

Click on your name in the administration menu.

**General**: your name, your email and your language (English or French).

**Security**: your password and the two-factor authentication. If you enable it, a code is sent to your email each time you log in. The [emails](#smtp-management) must be configured first.

![Two-factor authentication](images/advanced_usage/admin/security-2fa.png)

**Preferences**: your time zone and your date format, and the separator and charset of your CSV exports.

![Preferences](images/advanced_usage/admin/admin-preferences-tab.png)

## System settings

Click on **Settings** in the administration menu. These settings apply to all the users.

| Setting | Description | Default |
|---------|-------------|---------|
| Rows per page | Number of rows in the lists | 20 |
| Maximum results | Maximum number of documents returned by a search | 1000 |
| Maximum document search time | A longer search is stopped, in seconds. `0` removes the limit. Keep it lower than the timeout of your web server. | 20 |
| Enable debug logs | Writes much more details in the logs. Only turn it on to analyse a problem. | Off |
| Log level | The minimum level of the messages to write | – |

The last two settings are only visible to super admins.

## SMTP Management

Myddleware sends emails for forgotten passwords, two-factor authentication, notifications and workflows. Click on **Settings**, then on the **SMTP Management** tab.

![Email settings](images/advanced_usage/system-settings/system-settings-smtp-config.png)

1. Choose a **Transport**:

   | Transport | What you need |
   |-----------|---------------|
   | SMTP | Host, port, user, password, encryption and authentication mode |
   | Gmail | User and [app password](https://support.google.com/accounts/answer/185833) |
   | Sendmail | Nothing: the mail service of the server is used |
   | Sendinblue | An API key of Brevo, the new name of Sendinblue |

2. Fill in the **Sender**: the address displayed as the sender. It is always mandatory.
3. Click on **Save SMTP config**, then on **Send test mail**. The message is sent to your own address.

To receive the statistics and the alerts, activate the [notification task](cron_jobs.md?id=notifications).

## Logs

The logs are in the directory `var/log`:

| File | Content |
|------|---------|
| `prod.log` | The interface and the API |
| `background.log` | The commands run with `--env=background`, such as the scheduled tasks |

You can also download the latest log file at the bottom of [your account](#your-account) page. A super admin can empty it there.

![Log actions](images/advanced_usage/admin/admin-bottom.png)

## Back up Myddleware

Save regularly:

- the **database**: rules, connectors, documents and users;
- the file **`.env.local`**: it contains `APP_SECRET`, without which the passwords of your connectors can't be read;
- the directories `config/jwt`, `src/Custom` and `src/Premium`, if they exist.

## Change the secret

The passwords of the connectors are encrypted with `APP_SECRET`. To replace it, make a backup, then run:

```bash
php bin/console myddleware:rotate-secret --generate --dry-run
php bin/console myddleware:rotate-secret --generate
```

The first command only checks that all the connectors can be converted. The second one generates a new secret, writes it in `.env.local` and encrypts the connectors again. Then update the URL of your [webhooks](advanced_usage.md?id=webhooks), as it depends on the secret.

If you have already changed `APP_SECRET` by hand, use the previous value:

```bash
php bin/console myddleware:rotate-secret --old-secret=<previous secret>
```
