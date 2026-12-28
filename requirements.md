# Requirements

This page lists what your server needs to run Myddleware 4.5. If you use Docker, everything is included in the containers: you only need [Docker](https://www.docker.com/) with Docker Compose.

## Software

| Software | Version | Used for |
|----------|---------|----------|
| [PHP](https://www.php.net/downloads.php) | **8.4 or above** | Running Myddleware, on the web server and on the command line |
| [MySQL](https://www.mysql.com/downloads/) | 8.4 or above | Storing the rules and the documents |
| Web server, e.g. [Apache](https://httpd.apache.org/) | – | With URL rewriting (`mod_rewrite` on Apache) |
| [Composer](https://getcomposer.org/download/) | 2.x | Installing the PHP libraries |
| [Node.js](https://nodejs.org/en/download/) | 20 or above | Building the interface |
| [Yarn](https://classic.yarnpkg.com/en/docs/install/) | 1.22 | Building the interface |
| [Git](https://git-scm.com/downloads) | – | Downloading Myddleware and upgrading it |

## PHP extensions

Required:

- `ctype`, `curl`, `iconv`, `json`, `mbstring`, `openssl`, `pdo_mysql`, `session`, `simplexml`, `tokenizer`
- `intl` and `zip`

Required by some connectors only:

| Connector | Extension |
|-----------|-----------|
| File | `ssh2` |
| Microsoft SQL | `pdo_sqlsrv` on Windows, `pdo_dblib` on Linux |
| OracleDB | `pdo_oci` |
| PostgreSQL | `pdo_pgsql` |

To list the installed extensions:

```bash
php -m
```

## Requirements of the previous versions

| Myddleware | PHP | Node.js | MySQL |
|------------|-----|---------|-------|
| 3.0 – 3.2 | 7.4 or 8.0 | 14 – 16 | 5.7 or above |
| 3.3 – 4.0 | 8.1 or 8.2 | 16 or above | 5.7 or above |
| 4.1 – 4.3.1 | 8.1 – 8.3 | 20 or above | 8.4 or above |
| 4.3.2 | 8.1 – 8.4 | 20 or above | 8.4 or above |
| **4.4 – 4.5** | **8.4 or above** | **20 or above** | **8.4 or above** |

To move from one of these versions, follow the [upgrade guide](upgrade.md).
