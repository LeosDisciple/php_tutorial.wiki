# Installation
## Package
_composer require monolog/monolog_

## Include in code
```PHP
<?php

echo "Let's do some logging!";

use Monolog\Logger;
use Monolog\Handler\StreamHandler;

require '../vendor/autoload.php';

// Create a logger instance
$log = new Logger('app');

// Add a handler (write logs to app.log)
$log->pushHandler(new StreamHandler(__DIR__ . '/app.log', Logger::DEBUG));

// Log messages
$log->info('User logged in', ['username' => 'johnny']);
$log->warning('Low disk space');
$log->error('Could not connect to database');

?>
```

# Read logs
1. Go into directory of the PHP file doing the logging
2. Open "app.log" file

# How to change log levels

# How to write into other channels
TODO