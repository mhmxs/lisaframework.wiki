# System Requirements

  * Apache 2 or other compatible webserver with rewrite module and “Allowoverride All” option for the virtual host
  * PHP 5.3

## Recommended libraries
  * PHP GD library, if you want to use "on the fly" image resizing system
  * PHP MCrypt library, if you want to use `libraries/Util/CipherCrypt.php` class

# Installation
  - Set up the webserver virtual host, to webroot directory and enable rewrite modul on virtual host.
  - In UNIX like system run setpermissions.sh from install/permissions directory.
  - Create `tmp` directory in project root.


### Piece of advice
  * In webroot/.htaccess php_flag display_errors 1, so if you are not in developement stage, set this flag to 0.
  * LISA defaultly hide all error message, specify write errors in log files in tmp/log directory.
  * Autoloader index classes by namespace, the Core classes are in system/libraries diretory, and the others in libraries directory.