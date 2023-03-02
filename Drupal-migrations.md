# Handy stuff

## Log field output after running process plugins over it

Chain the `log` plugin on the end to see the result in the migration logs (`drush migrate:message <migration-name>`):

```
-
  plugin: some plugin
  source: my_field
-
  plugin: log
```

## Skip and log invalid rows

Use the [`skip_on_empty` process plugin](https://api.drupal.org/api/drupal/core%21modules%21migrate%21src%21Plugin%21migrate%21process%21SkipOnEmpty.php/class/SkipOnEmpty)

```
  some_field:
    -
      plugin: skip_on_empty
      method: row
      source: my_source_date
      message: 'Field "my_source_date" is missing'
```

Then inspect the logs with `drush migrate:message <migration_id>`

**Note** that if a row fails at any point, the migration will skip it without evaluating the remaining fields i.e. if there are 3 issues, it will only log the first. 

# Common Drupal migration issues

## Source file cannot be found despite a valid path

If a migration source points to a file somewhere in Drupal with an absolute path, you may get a `File not found` error when running the migration:

```yml
source:
  plugin: 'csv'
  path: '/modules/custom/some_migration_module/source/some-stuff.csv'
```

`File "/modules/custom/some_migration_module/source/some-stuff.csv" was not found.`

The solution is to use either a relative or full path (root level) - the migration module can't find absolute paths from the same level apparently. I suspect Drush is run from the host root directory (normally `/app/` or `/html/` or `/www/`).

The easiest way to get the full path is navigate to the folder on the server and run `$ pwd`.

```
WORKS
path: 'modules/custom/some_migration_module/source/some-stuff.csv'

WORKS
path: '/app/web/modules/custom/some_migration_module/source/some-stuff.csv'

FAIL
path: '/modules/custom/some_migration_module/source/some-stuff.csv'
```

## Can't see what the actual migration result is for a processed field

Chain the `log` plugin on the end to see the result in the migration logs (`drush migrate:message <migration-name>`):

```
-
  plugin: some plugin
  source: my_field
-
  plugin: log
```

## Date fields

*Learned migrating CSV data into Taxonomy Terms containing multiple additional fields.*

If attempting to migrate a date field and:

1. The date field doesn't appear in the Drupal field; or
2. The migration shows an error like:

```txt
<migration id>:field_my_date:format_date: Format date plugin could 
not transform '6-9-2022' using the format 'd-n-Y'. 
Error: The created date does not match the input value
```

First check your source data formatting, then check how you are trying to interpret it:

Here's the same date formatted in several ways: 

* 1/11/1995
* 01/11/95
* Mon 1 November 1995
* 1-11-95 03:12pm
* 1-11-95 15:12
* 87678545893475 (made up Unix timestamp)

You need to identify exactly what format your input date is using:

Source: `1/11/1995`

You can convert some aspects to be more timestamp-friendly, like replacing slashes with dashes:

```yml
field_my_date:
    -
      plugin: str_replace
      source: date_issued
      search: '/'
      replace: '-'
```

The resulting date format must then be expressed using [PHP date timecode characters](https://www.php.net/manual/en/function.date.php).
In the example below, the code would be chained to the `str_replace` plugin above, hence no `source` key.

```yml
-
  plugin: format_date
  from_format: 'j-n-Y'  <---- not 'd/m/Y', leading zeroes requires a different character
  to_format: 'Y-m-d'
```

Finally, while the migration may successfully import a date that doesn't mean Drupal will take it. Depending on the field you're trying to import into, you may need to include the time as well.

For `day month year` date fields, Drupal expects a date in the `Y-m-d` format. 

For if it's a Date/Time field, Drupal expects `Y-m-d\TH:i:s` (TBC)