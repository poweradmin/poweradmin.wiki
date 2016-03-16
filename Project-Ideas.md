## Database
* Add support of charset and collation selection for other database (currently implemented only for MySQL)
_Implemented possibility to select charset for mysql/pgsql at installation-process_
* Check if $db_ssl_ca was used and restore functionality

## Migration
* Allow to migrate from old password hashing (md5) to new and safer (bcrypt)

## Installer
* Add system check page to installer (if all modules are installed - gettext, mcrypt, session and etc)
_Already implemented in new installer_