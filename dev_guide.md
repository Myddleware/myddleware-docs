# Developer's guide

This page explains how to add a connector to Myddleware, and how to change its behaviour without losing your changes at the next upgrade.

Myddleware is written in PHP 8.4 with [Symfony 7](https://symfony.com/doc/current/index.html). The interface is built with Webpack Encore.

## Development environment

[Install Myddleware](installation.md), then set these values in `.env.local`:

```env
APP_ENV=dev
APP_DEBUG=true
```

| Command | Use |
|---------|-----|
| `yarn watch` | Builds the interface again at each change |
| `php bin/console cache:clear` | Needed after you add a class |
| `php bin/phpunit` | Runs the tests |

| Directory | Content |
|-----------|---------|
| `src/Solutions` | The connectors |
| `src/Manager` | The logic: rules, documents, formulas, tasks |
| `src/Command` | The [commands](commands.md) |
| `src/Custom` | Your own code (see [Custom code](#custom-code)) |
| `var/log` | The logs |

## Create a connector

A connector is a class that extends [`solution`](https://github.com/Myddleware/myddleware/blob/main/src/Solutions/solution.php). Myddleware takes care of the rules, the documents and the errors. Your class only has to log in, describe the modules, and read or write the records.

The application must have an API that can return the records modified since a date.

The name of the connector is always written in lower case, without spaces. In this example, it is `myconnector`.

### 1. Declare the connector

Add a line to `$solutionData`, in `src/DataFixtures/LoadSolutionData.php`:

```php
['name' => 'myconnector', 'active' => 1, 'source' => 1, 'target' => 1],
```

Then change `src/Manager/SolutionManager.php` in three places:

```php
// 1. With the other "use" lines
use App\Solutions\myconnector;

// 2. In the array $solutions
public static array $solutions = [
    // ...
    'myconnector',
];

// 3. In the parameters of the constructor, with the same name
public function __construct(
    // ...
    myconnector $myconnector
) {
```

### 2. Create the class

Create `src/Solutions/myconnector.php`. This example is a complete connector for a REST API:

```php
<?php

namespace App\Solutions;

use Symfony\Component\Form\Extension\Core\Type\PasswordType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\HttpClient\HttpClient;

class myconnector extends solution
{
    // Fields always read, even if they are not mapped in the rule
    protected array $required_fields = ['default' => ['id', 'updated_at']];

    // The fields of the connector form
    public function getFieldsLogin(): array
    {
        return [
            ['name' => 'url', 'type' => TextType::class, 'label' => 'solution.fields.url'],
            ['name' => 'apikey', 'type' => PasswordType::class, 'label' => 'solution.fields.apikey'],
        ];
    }

    // Check the credentials
    public function login($paramConnexion)
    {
        parent::login($paramConnexion);
        try {
            $this->request('GET', 'me');
            $this->connexion_valide = true;
        } catch (\Exception $e) {
            $this->logger->error($e->getMessage());

            return ['error' => $e->getMessage()];
        }
    }

    // $type is "source" or "target"
    public function get_modules($type = 'source')
    {
        return ['contacts' => 'Contacts'];
    }

    public function get_module_fields($module, $type = 'source', $param = null): array
    {
        parent::get_module_fields($module, $type);
        foreach (['firstname' => 'First name', 'lastname' => 'Last name', 'email' => 'Email'] as $name => $label) {
            $this->moduleFields[$name] = [
                'label' => $label,
                'type' => 'varchar(255)',
                'type_bdd' => 'varchar(255)',
                'required' => ('email' === $name),
                'required_relationship' => 0,
                'relate' => false,
            ];
        }

        return $this->moduleFields;
    }

    // The field that contains the modification date
    public function getRefFieldName($param)
    {
        return 'updated_at';
    }

    // Return the list of the records
    public function read($param)
    {
        // Search a specific record
        if (!empty($param['query']['id'])) {
            return [$this->request('GET', $param['module'].'/'.$param['query']['id'])];
        }
        // Search with other criteria (duplicates), or read the records modified since the reference date
        $filters = !empty($param['query']) ? $param['query'] : [
            'updated_after' => $this->dateTimeFromMyddleware($param['date_ref']),
        ];

        return $this->request('GET', $param['module'], $filters + ['limit' => $param['limit']]);
    }

    // Return the ID of the new record
    protected function create($param, $record, $idDoc = null)
    {
        return $this->request('POST', $param['module'], $record)['id'];
    }

    // Return the ID of the modified record
    protected function update($param, $data, $idDoc = null)
    {
        $id = $data['target_id'];
        unset($data['target_id']);
        $this->request('PUT', $param['module'].'/'.$id, $data);

        return $id;
    }

    // Dates of the application => dates of Myddleware
    protected function dateTimeToMyddleware($dateTime)
    {
        return (new \DateTime($dateTime))->setTimezone(new \DateTimeZone('UTC'))->format('Y-m-d H:i:s');
    }

    // Dates of Myddleware => dates of the application
    protected function dateTimeFromMyddleware($dateTime)
    {
        return (new \DateTime($dateTime, new \DateTimeZone('UTC')))->format('Y-m-d\TH:i:s\Z');
    }

    private function request(string $method, string $path, array $data = []): array
    {
        $response = HttpClient::create()->request($method, rtrim($this->paramConnexion['url'], '/').'/'.$path, [
            'auth_bearer' => $this->paramConnexion['apikey'],
            ('GET' === $method ? 'query' : 'json') => $data,
        ]);

        // Throws an exception if the application returns an error
        return $response->toArray();
    }
}
```

### 3. Load it

```bash
php bin/console doctrine:fixtures:load --append
php bin/console cache:clear
```

The connector is now available in **Connectors > Create Connector**.

To add a logo, put a 64 × 64 pixel PNG file in `assets/images/solution`, with the name of the connector, then run `yarn build`.

### 4. Test it

1. Create a connector and click on **Test**: this calls `login()`.
2. Create a rule: this calls `get_modules()` and `get_module_fields()`.
3. In the **Parameters** tab, choose a reference date in the past, save, and click on **Simulate documents**: this calls `read()`.
4. Run the rule, or send one record:

   ```bash
   php bin/console myddleware:readrecord <rule> id <record id> --env=background
   ```

5. To send the same document again while you develop:

   ```bash
   php bin/console myddleware:massaction rerun document <document id> --env=background
   ```

## Methods of a connector

| Method | Mandatory | Role |
|--------|-----------|------|
| `getFieldsLogin()` | Yes | Fields of the connector form |
| `login($paramConnexion)` | Yes | Checks the credentials and sets `$this->connexion_valide` to `true` |
| `get_modules($type)` | Yes | Modules, as `name => label` |
| `get_module_fields($module, $type, $param)` | Yes | Fields of a module |
| `getRefFieldName($param)` | For a source | Name of the field used as the reference date |
| `getIdName($module)` | If it isn't `id` | Name of the field that contains the ID |
| `read($param)` | Yes | Returns the list of the records. Also needed for a target, to search for duplicates and to read the history. |
| `create($param, $record, $idDoc)` | For a target | Creates a record and returns its ID |
| `update($param, $data, $idDoc)` | For a target | Updates the record `$data['target_id']` and returns its ID |
| `delete($param, $data)` | No | Deletes the record `$data['target_id']` and returns its ID. Also set `$sendDeletion` to `true`. |
| `getFieldsParamUpd($type, $module)` | No | Adds options to the parameters of the rule |

### Parameters of read

| Key of `$param` | Content |
|-----------------|---------|
| `module` | The module to read |
| `fields` | The fields to return |
| `date_ref` | The reference date, in the format of Myddleware: `Y-m-d H:i:s` in UTC |
| `query` | If it isn't empty, search with these criteria instead of the date, e.g. `['id' => 12]` |
| `limit` | The maximum number of records |
| `ruleParams` | The parameters of the rule, such as `mode` |

Return a list of records, sorted by modification date if the application allows it. Each record is an array `field => value`. Myddleware adds the ID and the reference date, and saves the next reference date.

### Errors

If something fails in `read()`, `create()`, `update()` or `delete()`, throw an exception with a clear message. Myddleware puts the document in error and displays the message to the user.

In `login()`, catch the exception and return `['error' => $message]`, as in the example.

Never write credentials in the logs.

### Webhooks

A connector can receive the [webhooks](advanced_usage.md?id=webhooks) of its application if it implements these methods. See [zoom.php](https://github.com/Myddleware/myddleware/blob/main/src/Solutions/zoom.php) for a complete example.

| Method | Role |
|--------|------|
| `isWebhookAvailable()` | Returns `true` |
| `webhookValidate($request, $paramConnexion)` | Checks the signature of the request |
| `webhookParse($request)` | Converts the request into a list of events |
| `webhookChallenge($request, $paramConnexion)` | Optional. Answers the validation request of the application. |
| `getWebhookRecord($module, $payloads)` | Optional. Builds the record from the event. By default, Myddleware reads the record in the application with its ID. |

Each event returned by `webhookParse()` contains `module`, `record_id`, `event_type`, `external_id`, `deletion` and `payload`. The `external_id` is used to ignore an event received twice.

Also return `$this->getWebhookParam()` in `getFieldsParamUpd()`, to let the user activate the webhooks in the rule.

## Custom code

If you change a standard file of Myddleware, the next upgrade will be blocked or your change will be lost. Write your code in `src/Custom` instead: this directory is ignored by Git and never changed by an upgrade.

### Change a connector

Create a class with the name of the connector followed by `custom`. Myddleware uses it automatically instead of the standard one. For example, in `src/Custom/Solutions/suitecrmcustom.php`:

```php
<?php

namespace App\Custom\Solutions;

use App\Solutions\suitecrm;

class suitecrmcustom extends suitecrm
{
    protected function create($param, $record, $idDoc = null)
    {
        $record['lead_source'] = 'Myddleware';

        return parent::create($param, $record, $idDoc);
    }
}
```

### Change the logic of Myddleware

In the same way, create a class with the name of the manager followed by `Custom`. For example, in `src/Custom/Manager/DocumentManagerCustom.php`:

```php
<?php

namespace App\Custom\Manager;

use App\Manager\DocumentManager;

class DocumentManagerCustom extends DocumentManager
{
    // Override the methods to change
}
```

You can extend these classes: `DocumentManager`, `RuleManager`, `JobManager`, `SolutionManager`, `FormulaManager`, `FormulaFunctionManager`, `NotificationManager`, `TemplateManager`, `ToolsManager`, `LoadExternalListManager` and `UpgradeManager`.

With Myddleware Premium, `DocumentManager`, `JobManager` and `ToolsManager` have a Premium version. In this case, extend that one, for example `App\Premium\Manager\DocumentManagerPremium`. Otherwise, your class replaces the Premium features.

Clear the cache after you add a class:

```bash
php bin/console cache:clear
```

### Other customisations

| Need | Where |
|------|-------|
| Settings of your instance | `.env.local` |
| Your own services | `config/services_custom.yaml` |
| A PHP function in the formulas | `formula_extra_functions`, see [Formulas](formulas.md?id=add-your-own-functions) |

At each upgrade, test your custom code: the standard methods that you override may have changed. The changes of this version are listed in [What's new](whats_new.md?id=for-developers).

## Contribute

You can report a problem or suggest a feature in the [issues](https://github.com/Myddleware/myddleware/issues). To propose a change:

1. Fork the [repository](https://github.com/Myddleware/myddleware) and create a branch.
2. Follow the [Symfony coding standards](https://symfony.com/doc/current/contributing/code/standards.html).
3. Run the tests.
4. Open a [pull request](https://github.com/Myddleware/myddleware/pulls) that explains the need and how to test the change.

This documentation has its own [repository](https://github.com/Myddleware/myddleware-docs). Corrections are welcome too.
