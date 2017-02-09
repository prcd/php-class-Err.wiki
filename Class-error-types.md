## Class error types

PHP's errors are categorised into three types: minor, major and fatal.

* Minor errors are ignored (not logged) if no other error types occur
* If a major error occurs *all* errors are logged silently in the defined log file
* Any other error (fatal) causes the application to terminate, the final action depends on parameter settings

## Default PHP error categorisation

By default, PHP errors are categorised as follows,
* minor
  * `E_NOTICE`
  * `E_USER_NOTICE`
  * `E_STRICT`
* major
  * `E_WARNING`
  * `E_CORE_WARNING`
  * `E_COMPILE_WARNING`
  * `E_USER_WARNING`
  * `E_DEPRECATED`
  * `E_USER_DEPRECATED`
* fatal
  * Any error not listed above

## Overriding default values

On initialisation, submit the parameters `errors_minor` and `errors_major` to override the default values. The following constants may be submitted (any other value will result in an Exception),

* `E_WARNING`
* `E_NOTICE`
* `E_CORE_WARNING`
* `E_COMPILE_WARNING`
* `E_USER_WARNING`
* `E_USER_NOTICE`
* `E_STRICT`
* `E_RECOVERABLE_ERROR`
* `E_DEPRECATED`
* `E_USER_DEPRECATED`

If an error is defined for both minor and major, the error will be treated as major. Any error type not defined becomes fatal.

## Examples

Set the default values,

```php
$parameters = [
  'errors_major' => E_WARNING | E_CORE_WARNING | E_COMPILE_WARNING | E_USER_WARNING | E_DEPRECATED | E_USER_DEPRECATED,
  'errors_minor' => E_NOTICE | E_USER_NOTICE | E_STRICT
);
```

Log all errors (nothing is categorised as minor),

```php
$parameters = [
  'errors_major' => E_WARNING | E_NOTICE | E_CORE_WARNING | E_COMPILE_WARNING | E_USER_WARNING | E_USER_NOTICE | E_STRICT | E_RECOVERABLE_ERROR | E_DEPRECATED | E_USER_DEPRECATED,
  'errors_minor' => 0
);
```

All errors are fatal (if any error is triggered the application will terminate),

```php
$parameters = [
  'errors_major' => 0,
  'errors_minor' => 0
];
```