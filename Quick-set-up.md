**1.**
Create a directory for the log file and add an empty file called errors.txt. Ensure file has write permissions.

**2.**
Initialise as early as possible. The minimum required parameters is the log directory path.

```php
include '/path/to/Err.php';

Err::init([
  'log_directory' => '/path/to/log/dir'
]);
```

**3.**
That's it. The default mode is development so fatal errors will be dumped to screen with backtrace data.

## More info

* Class error types - fatal, major and minor
* Class modes
* Reading the log file
* Custom fatal error handling