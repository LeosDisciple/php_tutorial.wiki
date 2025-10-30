# Configure Apache for routing
This represents the .htaccess file that routes the different server calls to the controller:
```apache
# Enable URL rewriting
RewriteEngine On
RewriteBase /

# Skip existing files and directories (serve static assets normally)
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

# Only rewrite requests matching our REST API endpoints

# ---- Auth endpoints ----
RewriteRule ^auth/register/?$ controller.php [QSA,L]
RewriteRule ^auth/verification/confirm/?$ controller.php [QSA,L]
RewriteRule ^auth/login/?$ controller.php [QSA,L]
RewriteRule ^auth/logout/?$ controller.php [QSA,L]

# ---- Userdata endpoints ----
RewriteRule ^userdata/?$ controller.php [QSA,L]
RewriteRule ^userdata/lock/?$ controller.php [QSA,L]

# ---- Optional: homepage to controller ----
RewriteRule ^$ controller.php [QSA,L]

# ---- Fallback: ANY other path goes to controller ----
# $1 is the unmatched path (no leading slash). B escapes it for safety.
RewriteRule ^(.+)$ controller.php?route=$1 [QSA,L,B]
```

# Routing in PHP
This is the code that reacts to the calls a reroutes them to a function handling the call:
```PHP
<?php

/* 
---------------
 SETUP LOGGING 
---------------
*/

use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Dotenv\Dotenv;

require 'vendor/autoload.php';

// Load environment variables
$dotenv = Dotenv::createImmutable(__DIR__);
$dotenv->load();

// Read environment variables (with defaults)
$appEnv = $_ENV['APP_ENV'] ?? 'prod';
$logPath = $_ENV['LOG_PATH'] ?? __DIR__ . '/app.log';

// Choose log level based on environment
$logLevel = ($appEnv === 'dev') ? Logger::DEBUG : Logger::WARNING;

// Create logger
$log = new Logger('myapp');
$log->pushHandler(new StreamHandler($logPath, $logLevel));

/* 
---------
 ROUTING 
---------
*/
$log->info("Backend called");

// Retrieving route and method
$path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH); // e.g. "/auth/login"
$method = $_SERVER['REQUEST_METHOD'];                     // GET/POST/PUT/DELETE

$log->debug("Incoming request", [
    'path' => $path,
    'method' => $method
]);

// Reacting to route
switch ($path) {
    case '/':
        route_homepage();
        break;
    case '/auth/register/':
        route_auth_register();
        break;
    case '/auth/verification/confirm/':
        route_auth_verification_confirm();
        break;
    case '/auth/login/':
        route_auth_login();
        break;
    case '/auth/logout/':
        route_auth_logout();
        break;
    case '/userdata/':
        route_userdata();
        break;
    case '/userdata/lock/':
        route_userdata_lock();
        break;
    default:
        route_unknown();
        break;
}

/* 
------------------
 ROUTED FUNCTIONS
------------------
*/
function route_homepage() {
    echo "<br>Welcome to the homepage =D";
}

function route_auth_register() {
    echo "<br>Register";
}

function route_auth_verification_confirm() {
    echo "<br>Verification confirmed 😎!";
}

function route_auth_login() {
    echo "<br>Logged in ✅";
}

function route_auth_logout() {
    echo "<br>Logged out ➡️";
}

function route_userdata() {
    echo "<br>Gimme data, Boy 😊";
}

function route_userdata_lock() {
    echo "<br>Locked and not loaded 🔒";
}

function route_unknown() {
    echo "<br>Route UNKNOWN...";
}

?>
```

