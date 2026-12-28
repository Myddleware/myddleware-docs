# Myddleware API

With the API, another application can run rules, send a record immediately or reload the documents in error.

The address of the API is the address of your Myddleware followed by `/api`. The examples of this page use `https://myddleware.example.com/api`. The documentation of your own instance is available at `/api/docs`.

## Create the keys

The API uses a pair of keys to sign its tokens. Create them once:

```bash
php bin/console lexik:jwt:generate-keypair
```

If this command fails, use OpenSSL. Enter the value of `JWT_PASSPHRASE` (in the file `.env` or `.env.local`) when a passphrase is asked:

```bash
mkdir -p config/jwt
openssl genpkey -out config/jwt/private.pem -aes256 -algorithm rsa -pkeyopt rsa_keygen_bits:4096
openssl pkey -in config/jwt/private.pem -out config/jwt/public.pem -pubout
```

The web server must be able to read these two files. Never publish the private key.

## Log in

Send the credentials of a Myddleware user:

```bash
curl -X POST https://myddleware.example.com/api/login_check \
  -H "Content-Type: application/json" \
  -d '{"username": "api.user", "password": "<password>"}'
```

The response contains a token:

```json
{ "token": "eyJ0eXAiOiJKV1QiLCJhbGciOi..." }
```

Send this token in the header `Authorization` of all the other requests:

```
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOi...
```

After 5 failed attempts, the login is blocked for 15 minutes. A disabled user can't log in.

## Requests and responses

All the requests use the method `POST`, with a JSON body.

| Request | Action |
|---------|--------|
| [`/api/synchro`](#synchro) | Runs one rule or all the active rules |
| [`/api/read_record`](#read_record) | Sends a specific record |
| [`/api/delete_record`](#delete_record) | Deletes a record in the target application |
| [`/api/mass_action`](#mass_action) | Reloads, cancels or deletes documents |
| [`/api/rerun_error`](#rerun_error) | Reloads the documents in error |

They all return the same structure:

```json
{
  "error": "",
  "jobId": "6331b6f35a1ff4.39548442",
  "jobData": {
    "Close": 1,
    "Cancel": 0,
    "Open": 0,
    "Error": 0,
    "duration": 0.64,
    "jobError": "",
    "documents": [
      {
        "id": "5e78c4c5f27231.38354025",
        "rule_id": "5e5e5535564c0",
        "status": "Send",
        "global_status": "Close",
        "type": "U",
        "source_id": "460",
        "target_id": "e559cfe4-4e41-e2da-235e-5e63a985d98e"
      }
    ]
  }
}
```

Two levels must be checked:

- `error` is empty if the request was processed;
- `Close`, `Cancel`, `Open` and `Error` count the documents by [global status](basic_usage.md?id=statuses-and-types). A request without any error can contain documents in error.

### synchro

Runs a rule. Use `ALL` to run all the active rules.

```json
{ "rule": "631848032ab82" }
```

| Parameter | Description |
|-----------|-------------|
| `rule` | ID of the rule, or `ALL` |
| `force` | Optional. `true` runs the rule even if it isn't active. |

### read_record

Reads a record in the source application and sends it to the target. Call it when a record is saved, to synchronise it immediately.

```json
{
  "rule": "631848032ab82",
  "filterQuery": "id",
  "filterValues": "1256"
}
```

| Parameter | Description |
|-----------|-------------|
| `rule` | ID of the rule |
| `filterQuery` | The field used to search the record, usually `id` |
| `filterValues` | The value to search. Separate several values with commas. |

### delete_record

Deletes in the target application the record that a rule has sent.

```json
{
  "rule": "5e5e5535564c0",
  "recordId": "465",
  "reference": "2026-03-09 12:14:36",
  "email": "test@example.com"
}
```

| Parameter | Description |
|-----------|-------------|
| `rule` | ID of the rule |
| `recordId` | ID of the record in the **source** application |
| `reference` | The reference date of the record |
| `asynchronousDeletion` | Optional. `true` only creates the document: the record is deleted the next time the rule runs. |
| Other fields | Optional. The values of the fields of the rule, needed if its filters or its formulas use them. |

### mass_action

Processes several documents at once. The parameters are those of the command [`massaction`](commands.md?id=mass-actions).

```json
{
  "action": "rerun",
  "dataType": "document",
  "ids": "5e6685af04d858.22701783,5e6685fd2cfbb8.35868016"
}
```

| Parameter | Description |
|-----------|-------------|
| `action` | `rerun`, `cancel`, `remove`, `restore` or `changeStatus` |
| `dataType` | `document` or `rule` |
| `ids` | IDs of the documents or of the rules, separated by commas |
| `forceAll` | Optional. `Y` includes the closed and cancelled documents. |
| `fromStatus`, `toStatus` | With `changeStatus` only |

### rerun_error

Reloads the documents in error.

```json
{ "limit": 100, "attempt": 5 }
```

| Parameter | Description |
|-----------|-------------|
| `limit` | Maximum number of documents to reload |
| `attempt` | Documents with more attempts are ignored |

## Changes from the previous versions

`/api/statistics` no longer exists. The counters of each request are in `jobData`.

If you use a [Postman](https://documenter.getpostman.com/view/1328767/SzS7QmCj?version=latest) collection or your own script, check that `delete_record` sends JSON and not a form.
