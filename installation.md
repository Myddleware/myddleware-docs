# Install Myddleware

This page is for a **new installation**. If you already use Myddleware, follow the [upgrade guide](upgrade.md) instead.

Choose between:

- [Docker](#install-with-docker): the quickest way to try Myddleware;
- [your own server](#install-on-your-server): check the [requirements](requirements.md) first.

## Install on your server

### 1. Download Myddleware

From the root of your web server, for example `/var/www/html`:

```bash
git clone https://github.com/Myddleware/myddleware.git
cd myddleware
composer install --ignore-platform-reqs
yarn install
yarn build
```

?> The option `--ignore-platform-reqs` is required, even with the right version of PHP.

We recommend Git because it makes the upgrades much easier.

The web server must be able to write in `var/`, and in the Myddleware directory during the installation, to create the file `.env.local`:

```bash
chown -R www-data:www-data .
```

### 2. Create the database

```sql
CREATE DATABASE myddleware;
CREATE USER 'myddleware'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON myddleware.* TO 'myddleware'@'localhost';
```

### 3. Configure Myddleware

You can use the installation wizard or the command line.

<!-- tabs:start -->

#### **From the browser**

Open `http://<your-domain>/myddleware/public/` and click on **Install Myddleware**. The wizard:

1. checks that your server meets the requirements;
2. asks for the connection to the database, tests it and creates the tables;
3. creates your administrator account.

![Form to create the administrator account](images/register_form.png)

#### **From the command line**

Create a file `.env.local` at the root of Myddleware. It contains the settings of your instance and is never overwritten by an upgrade:

```env
DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
DATABASE_NAME=myddleware
DATABASE_USER=myddleware
DATABASE_PASSWORD='<password>'

APP_ENV=prod
APP_DEBUG=false
APP_SECRET=<your secret>
```

Generate your own `APP_SECRET`:

```bash
php -r "echo bin2hex(random_bytes(16));"
```

Create the tables, load the initial data and create your administrator account:

```bash
php bin/console doctrine:schema:update --force
php bin/console doctrine:fixtures:load --append
php bin/console myddleware:add-user --superadmin
```

![Command to add a user](images/add_user_command.png)

<!-- tabs:end -->

!> `APP_SECRET` encrypts the passwords of your connectors. Keep a copy of it. To change it later, use the command [`myddleware:rotate-secret`](commands.md?id=configuration).

### 4. Secure the web server

Only the directory `public/` must be reachable from the Internet. The other directories contain your settings. For a production server, point the domain directly to `public/`:

```apache
<VirtualHost *:80>
    ServerName myddleware.example.com
    DocumentRoot /var/www/html/myddleware/public

    <Directory /var/www/html/myddleware/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Use HTTPS in production.

### 5. Schedule the synchronisation

Your rules only run automatically once a scheduled task is configured on the server. See [Scheduled tasks](cron_jobs.md).

## Install with Docker

```bash
git clone https://github.com/Myddleware/myddleware.git
cd myddleware
mysql_password=<password> mysql_root_password=<root password> docker compose up -d --build
```

On Windows, or to avoid typing the passwords each time, write them in a file `.env.docker` and add `--env-file .env.docker` to the `docker compose` commands:

```env
mysql_password=<password>
mysql_root_password=<root password>
```

Open <http://localhost:30080/index.php/> and click on **Install Myddleware**. Enter these values for the database:

| Field | Value |
|-------|-------|
| Host | `mysql` |
| Port | `3306` |
| Database name | `myddleware` |
| User | `myddleware` |
| Password | your `mysql_password` (`secret` by default) |

The settings are saved in the container, in the file `.env.local`. Copy this file to your Myddleware directory: otherwise, it is lost when the container is rebuilt.

```bash
docker compose cp myddleware:/var/www/html/.env.local .env.local
```

No synchronisation is scheduled by default in the container. To run all the active rules every 5 minutes, add this line to the crontab of the **host**:

```bash
*/5 * * * * cd /path/to/myddleware && docker compose exec -T myddleware php bin/console myddleware:synchro ALL --env=background
```

## Next step

Create your first connector and your first rule: see [Basic usage](basic_usage.md).
