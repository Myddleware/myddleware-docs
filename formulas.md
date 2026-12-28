# Formulas

A formula calculates the value of a target field. Use it to join several source fields, change a format, translate a list of values or find a related record.

To write one, click on the formula icon (`</>`) next to a target field, when you create or edit a rule.

![Formula editor](images/basic_usage/rule/rule_required_field.png)

Myddleware checks the formula when you save it. If it isn't valid, the reason is displayed. To see the result on real data, use the [simulation](basic_usage.md?id=simulate).

## Syntax

A source field is written between braces: `{firstname}`. It must be selected as a source of the target field.

| I want to... | Formula |
|--------------|---------|
| Join values | `{firstname} ~ " " ~ {lastname}` |
| Insert fields in a text | `"Client: {firstname} {lastname}"` |
| Send a fixed value | `"Customer"` |
| Use a default value | `{phone} ?: "No phone"` |
| Apply a condition | `{status} == "active" ? "1" : "0"` |
| Combine conditions | `{status} == "active" && ({country} == "FR" \|\| {country} == "BE") ? "1" : "0"` |
| Search in a list | `{country} in ["FR", "BE"] ? "Europe" : "Other"` |
| Test an empty value | `isEmpty({email}) ? "mdw_no_send_field" : {email}` |
| Calculate | `{price} * {quantity}` |
| Create JSON | `json_encode({"name": {lastname}, "tags": ["a", "b"]})` |

Operators: `+` `-` `*` `/` `%` `**`, `==` `!=` `<` `>` `<=` `>=`, `&&` `||` `!`, `in`, `not in`, `??`, `?:` and `~`.

To display a name between braces instead of the value of the field, write `"\{name}"` or use single quotes: `'{name}'`.

?> The syntax used before version 4.5, `{firstname}." ".{lastname}`, is still accepted.

## Formulas on several lines

For more complex cases, use variables and conditions. Each statement ends with a semicolon, and the formula must always end with a `return`.

```
// The name of the country, with a default value
$code = upper(trim({country}));
if ($code == "FR") {
  return "France";
} elseif ($code == "BE") {
  return "Belgium";
}
return "Other";
```

- A variable can't be used inside a text. Write `"Hello " ~ $name`, not `"Hello $name"`.
- Loops are not available.

## Functions

The **Function Wizard** of the editor lists the most common functions.

### Text and numbers

| Function | Example | Result |
|----------|---------|--------|
| `trim`, `ltrim`, `rtrim` | `trim("  hello ")` | `hello` |
| `lower`, `upper` | `upper("Doe")` | `DOE` |
| `substr` | `substr("abcdef", -1)` | `f` |
| `replace` | `replace("-", "", "01-02")` | `0102` |
| `striptags` | `striptags("<p>Hello</p>")` | `Hello` |
| `round` | `round(12.345, 2)` | `12.35` |
| `ceil` | `ceil(525.6352)` | `526` |
| `abs` | `abs(-5)` | `5` |

You can use most of the functions of [PHP](https://www.php.net/manual/en/funcref.php), such as `str_replace`, `preg_replace`, `strlen` or `json_decode`. The functions that give access to the files, the system, the network or the configuration, and those that need a callback (`array_map`), are refused.

### Dates

| Function | Example | Result |
|----------|---------|--------|
| `date(format)` | `date("Y-m-d")` | Today's date |
| `changeFormatDate(date, old format, new format)` | `changeFormatDate("2024-09-16 12:00:00", "Y-m-d H:i:s", "d/m/Y")` | `16/09/2024` |
| `changeTimeZone(date, old zone, new zone)` | `changeTimeZone("2024-09-16 12:00:00", "America/Denver", "America/New_York")` | `2024-09-16 14:00:00` |

See the [date formats](https://www.php.net/manual/en/datetime.format.php) and the [time zones](https://www.php.net/manual/en/timezones.php).

### Translate a list of values

`changeValue(value, list, accept unknown)` replaces a value with the matching one:

```
changeValue({country}, "{'FR':'France','BE':'Belgium'}")
```

If the value isn't in the list, the document is in error. Add `1` as the last parameter to send an empty value instead.

`changeMultiValue(value, list, separator)` does the same with several values in one field. `FR;BE` becomes `France;Belgium`:

```
changeMultiValue({countries}, "{'FR':'France','BE':'Belgium'}", ";")
```

### lookup

`lookup` finds the ID of a record sent by **another rule**. For example, a rule sends the accounts and another one sends the contacts: each contact needs the ID of its account in the target application.

```
lookup({account_id}, "6b5432f1xxxxx", 0, 1)
```

| Parameter | Description |
|-----------|-------------|
| 1. Field | The source field that contains the ID of the related record |
| 2. Rule | The ID of the rule that sent the related record. It is displayed on the page of the rule. |
| 3. Error if empty | `1`: the document is in error if the field is empty. `0`: an empty value is sent. |
| 4. Error if not found | `1`: the document is in error if the related record hasn't been sent yet. `0`: an empty value is sent. |

With `1` as the last parameter, the document waits in error until the related record is sent. The task that [reloads the errors](cron_jobs.md?id=reloading-errors) then sends it.

Both rules must use the same two connectors, in the same direction or in the opposite one. Myddleware runs the rules in the right order. For complete examples, see [Link data across rules](advanced_usage.md?id=link-data-across-rules).

### getRecord and getRecords

`getRecord` reads a record directly in an application, even if no rule has sent it:

```
getRecord(4, "Accounts", "name", {account_id})?.name
```

| Parameter | Description |
|-----------|-------------|
| 1. Connector | The ID of the connector |
| 2. Module | The module to read |
| 3. Fields | The fields to return, separated by commas |
| 4. Value | The value to search |
| 5. Search field | The field used for the search. `id` by default. |
| 6. Ignore errors | `true`: an empty value is returned when the connection fails. By default, the document is in error. |

`?.` avoids an error when the record isn't found. To use several fields, save the record in a variable:

```
$account = getRecord(4, "Accounts", "name,country", {account_id});
if ($account?.country == "FR") {
  return $account.name ~ " (France)";
}
return $account?.name ?? "";
```

To search on several fields, write the values in an array:

```
getRecord(4, "Contacts", "email", [{name}, {city}], "name,city")?.email
```

`getRecords` has the same parameters, but returns the list of the values of **one** field for all the records found.

?> Each call reads the application, for each document. Prefer `lookup` when a rule already sends the related record.

### generateError

`generateError` puts the document in error with your message:

```
isEmpty({email}) ? generateError("The email is missing") : {email}
```

## Special values

A formula can return one of these values to change what Myddleware does:

| Value | Effect |
|-------|--------|
| `"mdw_no_send_field"` | The field isn't sent. The value in the target application doesn't change. |
| `"mdw_cancel_document"` | The document is cancelled. |
| `"mdw_error_transformed"` | The document is in error. |
| `"mdw_document_type"` | Replaced by the type of the document: `C` (creation), `U` (update) or `D` (deletion). |

For example, to send a password only when the user is created:

```
"mdw_document_type" == "C" ? {password} : "mdw_no_send_field"
```

## Use the values of the target application

When the target field is a list, the **Function Wizard** displays its values. Select one and click on the arrow to add it to the formula.

![List of the values of the target field](images/basic_usage/rule/rule_formula_target_type.png)

![Button to add the value to the formula](images/basic_usage/rule/formula_arrow_confirm.png)

## Add your own functions

A PHP function that isn't available can be added to the parameter `formula_extra_functions`, in `config/services.yaml`:

```yaml
parameters:
  formula_extra_functions: ['myCustomFunction']
```

!> Myddleware doesn't check these functions. Never add one that gives access to files, to the system or to callbacks.
