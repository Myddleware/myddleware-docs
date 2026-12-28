# Connector credentials

This page explains, for each application, which data Myddleware can read or send, and where to find the credentials to enter in the connector. To create the connector, see [Basic usage](basic_usage.md?id=create-a-connector).

?> Create a dedicated user or key for Myddleware in your applications, with access only to the data to synchronise. The screens of these applications change regularly: if a description is out of date, please [tell us](https://github.com/Myddleware/myddleware-docs/issues).

## Act-On

Myddleware can send data to the lists of Act-On and to their contacts.

You need your user, your password, your client ID and your client secret.

![Act-On connector](images/credentials/act-on_connector_credentials.png)

## Airtable

Myddleware can read, send and delete the records of any Airtable base.

![Airtable connector](images/credentials/airtable_connector_credentials.png)

- **Project ID**: the ID of your base. It starts with `app` and is in the address of the page when the base is open.

  ![ID of the base in the address](images/credentials/airtable_app_id_url.png)

- **API key**: a [personal access token](https://airtable.com/create/tokens). The former API keys no longer work. Give the token access to your base, and to its data and its structure.

## Brevo

| Module | Source | Target |
|--------|:------:|:------:|
| Contacts | ✔ | ✔ |
| Transactional emails | ✔ | – |
| Transactional email activity | ✔ | – |

You need your login (your email) and an API key. Create the key in [SMTP & API](https://app.brevo.com/settings/keys/api).

![Brevo connector](images/credentials/sendinblue_connector_credentials.png)

## ERPNext

Myddleware can read and send all the modules, including your own.

You need your URL, your user and your password.

![ERPNext connector](images/credentials/erpnext_connector_credentials.png)

## Eventbrite

| Module | Source | Target |
|--------|:------:|:------:|
| Events | ✔ | ✔ |
| Attendees | ✔ | – |

- **Token**: the private token of your [API key](https://www.eventbrite.com/platform/api-keys).
- **Organization ID**: optional. Your first organisation is used if it is empty.

Only the current and future events are read. The attendees are read for the events that aren't over, or that ended less than 30 days ago. You can change this period in the parameters of the rule. Myddleware doesn't publish the events it creates.

## File

Myddleware can read CSV files on a server, through SSH. This connector is a source only.

You need the host, the port, the user, the password and the directory of the files. The PHP extension `ssh2` must be installed.

![File connector](images/credentials/file_connector_credentials.png)

## HubSpot

| Module | Source | Target |
|--------|:------:|:------:|
| Contacts | ✔ | ✔ |
| Emails | – | ✔ |
| Notes | – | ✔ |
| Calls | – | ✔ |

You need the **access token** of a private app. The former API keys no longer work. Follow the [HubSpot documentation](https://developers.hubspot.com/docs/api/private-apps) to create the app, with the permissions to read and write the contacts.

## Iomad

Iomad is based on Moodle and offers the same modules. The configuration is described in [Moodle](#moodle).

You need the URL of your Iomad and a token.

![Iomad connector](images/credentials/iomad_connector_credentials.png)

## Magento

Compatible with Magento 2.

| Module | Source | Target |
|--------|:------:|:------:|
| Customers | ✔ | ✔ |
| Customer addresses | ✔ | – |
| Orders | ✔ | – |
| Order lines | ✔ | – |
| Products | ✔ | – |

You need the URL of your shop, and the user and password of an administrator.

![Magento connector](images/credentials/magento_connector_credentials.png)

## Mailchimp

| Module | Source | Target |
|--------|:------:|:------:|
| Campaigns | – | ✔ |
| Lists | – | ✔ |
| List members | – | ✔ |

?> This connector is disabled by default in new installations.

You need an API key. In Mailchimp, open your profile, then **Extras > API keys**.

![API keys page of Mailchimp](images/credentials/mailchimp_api_key.png)

![Mailchimp connector](images/credentials/mailchimp_connector_credentials.png)

## Microsoft Dynamics

There are two connectors. Both can read and send data, and need an application registered in [Microsoft Entra](https://entra.microsoft.com/), with its tenant ID, its client ID and a client secret.

**Dynamics Business Central** also needs the name of the environment, for example `production`.

![Dynamics Business Central connector](images/credentials/dynamics_business_connector_credentials.png)

**Dynamics CRM** also needs the URL of your organisation, for example `https://example.crm.dynamics.com`.

![Dynamics CRM connector](images/credentials/dynamics_crm_connector_credentials.png)

## Microsoft SQL Server

Myddleware can read and write all the tables of your Microsoft SQL database.

You need the host, the port, the name of the database, the user and the password. The PHP extension [`pdo_sqlsrv`](https://www.php.net/manual/en/sqlsrv.installation.php) (Windows) or [`pdo_dblib`](https://www.php.net/manual/en/ref.pdo-dblib.php) (Linux) must be installed.

![Microsoft SQL Server connector](images/credentials/microsoftsql_connector_credentials.png)

## Moodle

| Module | Source | Target |
|--------|:------:|:------:|
| Users | ✔ | ✔ |
| Courses | ✔ | ✔ |
| Groups | ✔ | ✔ |
| Group members | ✔ | ✔ |
| Enrolments | ✔ | ✔ |
| Unenrolments | – | ✔ |
| Notes | – | ✔ |
| User preferences | – | ✔ |
| Course completion, activity completion, completion percentage | ✔ | – |
| Last access to the courses | ✔ | – |
| Competencies | ✔ | – |
| Grades and quiz attempts | ✔ | – |

You need the URL of your Moodle and a token. Before you create the token, install the Myddleware plugin and create a dedicated user, as described below.

If you use custom fields for the users or the courses, enter their short names in the connector, separated by commas.

### 1. Install the plugin

The [Myddleware plugin](https://moodle.org/plugins/local_myddleware) contains the web services used by Myddleware. This video shows the whole configuration:

<video src="file/tuto_moodle_new.mp4" width="800" controls></video>

1. Download the plugin.
2. In Moodle, open **Site administration > Plugins > Install plugins**.

   ![Install plugins](images/moodle/install_plugins.png)

3. Select the archive and install it.

   ![Choose the archive](images/moodle/choose_file.png)

4. Click on **Continue** until the page **Upgrade Moodle database now**, then confirm.

   ![Upgrade the Moodle database](images/moodle/upgrade_database_moodle.png)

### 2. Enable the web services

1. Open **Site administration > Server > Web services > Overview**.

   ![Overview of the web services](images/moodle/overview.png)

2. Click on **Enable web services**, check the box and save.
3. Click on **Enable protocols** and enable **REST**.

   ![Enable the REST protocol](images/moodle/enable_protocols.png)

### 3. Create the user and the role

1. Open **Site administration > Users > Add a new user**. Create a user for Myddleware, with the authentication method **Web services authentication**. No password is needed.

   ![Create the user](images/moodle/create_user_role.png)

2. Download the [Myddleware role](https://github.com/Myddleware/moodle-local_myddleware/tree/main/role) with the highest version number.
3. Open **Site administration > Users > Permissions > Define roles** and click on **Add a new role**.

   ![Add a role](images/moodle/add_role.png)

4. Select the XML file, click on **Continue**, then on **Create this role** at the bottom of the page.

   ![Import the role](images/moodle/add_role_xml.png)

5. Open **Site administration > Users > Permissions > Assign system roles**, click on **Myddleware** and add your user.

   ![Assign the role to the user](images/moodle/myddleware_system.png)

### 4. Create the token

1. Open **Site administration > Server > Web services > External services** and click on **Authorised users** on the Myddleware line.

   ![External services](images/moodle/external_service.png)

2. Add your user. No missing capability must be displayed at the bottom of the page.

   ![Authorise the user](images/moodle/select_myddleware.png)

3. Open **Site administration > Server > Web services > Manage tokens** and create a token, with the user and the service of Myddleware.

   ![Create the token](images/moodle/create_token.png)

4. Copy the token.

### 5. Create the connector

In Myddleware, enter the URL of your Moodle and the token.

![Moodle connector](images/moodle/finally.png)

### Video: PrestaShop to Moodle

<video src="file/moodle_prestashop.mp4" width="800"  controls></video>

### Video: Salesforce to Moodle

<video src="file/tuto_moodle_salesforce.mp4" width="800"  controls></video>

## MySQL

Myddleware can read and write all the tables of your MySQL database.

You need the host, the port, the name of the database, the user and the password. The usual port is 3306.

![MySQL connector](images/credentials/mysql_connector_credentials.png)

## OracleDB

Myddleware can read and write all the tables of your Oracle database.

You need the host, the port, the name of the database, the user and the password. The PHP extension [`pdo_oci`](https://www.php.net/manual/en/ref.pdo-oci.php) must be installed.

![OracleDB connector](images/credentials/oracle_connector_credentials.png)

## PostgreSQL

Myddleware can read and write all the tables of your PostgreSQL database.

You need the host, the port, the name of the database, the user and the password. The PHP extension [`pdo_pgsql`](https://www.php.net/manual/en/ref.pdo-pgsql.php) must be installed.

![PostgreSQL connector](images/credentials/postgresql_connector_credentials.png)

## PrestaShop

Myddleware can read and send the data of the PrestaShop webservice: customers, addresses, products, orders...

You need the URL of your shop and a key:

1. In the back office, open **Advanced Parameters > Webservice**.
2. Enable the webservice and save.
3. Add a new key and click on **Generate**.
4. Select the permissions **View**, **Edit**, **Add** and **Fast view** for the data to synchronise.
5. Enable the key and save.

![PrestaShop connector](images/credentials/prestashop_connector_credentials.png)

## Salesforce

Myddleware can read and send all the objects, including your own. There are two connectors:

- **Salesforce** needs your user, your password, your security token, a consumer key and a consumer secret. In **Sandbox**, enter `1` for a test environment, or `0`;
- **Salesforce V2** needs the URL of your Salesforce, a consumer key and a consumer secret. Use it if you don't want to give a user and a password.

![Salesforce connector](images/credentials/salesforce_connector_credentials.png)

### Security token

1. In Salesforce, click on your avatar in the top right corner, then on **Settings**.
2. Open **My Personal Information > Reset My Security Token**.
3. Click on **Reset Security Token**. Salesforce sends you the new token by email.

![Reset the security token](images/credentials/salesforce_lightning_token.png)

### Consumer key and consumer secret

1. In **Setup**, open **Platform Tools > Apps > App Manager** and click on **New Connected App**.

   ![App Manager](images/credentials/salesforce_lightning_app_manager.png)

2. Enter a name and an email, then check **Enable OAuth Settings**.
3. In **Callback URL**, enter the URL of your Salesforce.
4. Add **Full access** to the selected scopes, then save.

   ![Settings of the connected app](images/credentials/salesforce_create_connected_app_form.png)

5. For the connector **Salesforce V2**, also enable the **Client Credentials Flow** and choose the user that runs it.
6. On the page of the app, click on **Manage Consumer Details** and enter the code received by email.

   ![Page of the connected app](images/credentials/salesforce_app_detail.png)

7. Copy the consumer key and the consumer secret.

   ![Consumer key and secret](images/credentials/salesforce_consumer_key.png)

## SugarCRM

Myddleware can read and send all the modules, including your own, with SugarCRM 6.2 and above.

You need your URL, your user and your password. The user must have the rights to read and edit the modules.

![SugarCRM connector](images/credentials/sugarcrm_connector_credentials.png)

## SuiteCRM

Myddleware can read and send all the modules, including your own. There are two connectors:

- **SuiteCRM** needs your URL, your user and your password;

  ![SuiteCRM connector](images/credentials/suitecrm_connector_credentials.png)

- **SuiteCRM 8** needs your URL, a client ID and a client secret. Create them in the administration of SuiteCRM, in **OAuth2 Clients and Tokens**, with the type *Client Credentials*.

## Vtiger

Myddleware can read and send all the modules, including your own.

You need your URL, your user and your access key. To find the key, open the user menu, then **My Preferences**. It is at the bottom of the page.

![Access key in Vtiger](images/credentials/vtiger_access_key.png)

![Vtiger connector](images/credentials/vtiger_connector_credentials.png)

## Yousign

Myddleware can read the data of Yousign, the electronic signature platform: procedures, members, files and users. This connector is a source only.

You need an API key. In **Sandbox**, enter `1` for a test environment, or `0`.

![Yousign connector](images/credentials/yousign_connector_credentials.png)

## Zoom

This connector is a source only.

| Module | Read by the API | Read by webhook |
|--------|:---------------:|:---------------:|
| Meetings, webinars | ✔ (by creation date) | ✔ |
| Meeting invitees | ✔ | – |
| Meeting participants, webinar participants | – | ✔ |
| Meeting events, webinar events | – | ✔ |

**Create the app**

1. On the [Zoom Marketplace](https://marketplace.zoom.us/), click on **Develop > Build App** and choose **Server-to-Server OAuth**.
2. Copy the **Account ID**, the **Client ID** and the **Client Secret** in the Myddleware connector.
3. Add the scopes to read the meetings and, if you need them, the webinars.
4. Activate the app.

**Configure the webhook**, to follow the participants and the events:

1. In the app, open **Feature** and copy the **Secret Token** in the field *Webhook secret token* of the connector. Save the connector.
2. Display the [URL of the webhook](advanced_usage.md?id=configure-a-webhook).
3. In Zoom, add an event subscription with this URL, then click on **Validate**.
4. Select the events: created, updated, deleted, started, ended, participant joined and participant left.
5. In the parameters of your rule, set **Read data from webhooks** to **Yes**.

## Zuora

Myddleware can read and send all the modules.

You need your user, your password and the [WSDL file](https://knowledgecenter.zuora.com/DC_Developers/G_SOAP_API/AB_Getting_started_with_the__SOAP_API/B_Zuora_WSDL) of your Zuora. In **Sandbox**, enter `1` for a test environment, or `0`.

![Zuora connector](images/credentials/zuora_connector_credentials.png)
