```php
Err::init($parameters);
```

# Inputs

`array $parameters` An associative array of parameters.

# Returns

`void`

# Description

Initialises the class with the parameters submitted as an associative array. The following is a complete list setting default values,

```php
$parameters = [
  `errors_major' => E_WARNING | E_CORE_WARNING | E_COMPILE_WARNING | E_USER_WARNING | E_DEPRECATED | E_USER_DEPRECATED,
  'errors_minor' => E_NOTICE | E_USER_NOTICE | E_STRICT,
  'fatal_action_custom' => null,
  'fatal_action_development' => null,
  'fatal_action_production' => null,
  'fatal_action_silent' => null,
  'log_data' => null,
  'log_directory' => null,
  'log_file' => 'errors.txt',
  'mode' => Err::MODE_DEVELOPMENT,
  'timestamp' => date('c')
];
```

The only required parameter is `log_directory`.