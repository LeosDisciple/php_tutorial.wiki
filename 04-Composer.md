# What is Composer?
Composer is PHP’s dependency manager — similar to npm (Node.js), pip (Python), or Maven (Java).
It automates the process of:
* Installing libraries and frameworks your project depends on,
* Resolving dependencies between those libraries,
* Autoloading all the necessary classes automatically.

Instead of manually downloading and including PHP libraries, you define them in a file, and Composer handles everything for you.

See https://getcomposer.org/

# Installing
https://getcomposer.org/download/

Check successful installation: composer -V

# Setup in a project
1. Go into root directory of project
2. composer init
   1. Creates composer.json and adds library (for e.g. _monolog/monolog_ for logging)
   2. Adds _/vendor_ to _.gitignore_
3. Composer install
   1. Installs libraries into _/vendor_
        1. Adds _autoload.php_ in _/vendor_ directory which can be included in your PHP code
   2. Creates _composer.lock_ which stores the exact libraries that you're using (good for deployment on other environments)

