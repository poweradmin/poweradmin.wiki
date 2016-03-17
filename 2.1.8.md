Poweradmin 2.1.8 is under development.
Please use GitHub's [issue tracker](https://github.com/poweradmin/poweradmin/issues) to report bugs or create new feature requests.

### Changes since 2.1.7

Dropped support for PHP 4, now you need at least PHP version 5.5.0.

**Features implemented:**
* [#173](../issues/173), [#178](../issues/178) Implemented modular authentication
* [#227](../pull/227) Added bcrypt as secure password storage

**Improvements:**
* [#164](../issues/164) Dropped support for MDB2 (2.4.1 stable was released on 2007-05-03)
* [#199](../issues/199) Updated valid TLD list
* [#204](../issues/204) LDAP bug in auth.inc.php
* Added new UI theme - to use it put `$iface_style = 'punk';` in inc/config.inc.php file
* Added ipv6 support to dynamic_update.php
* [#234](../issues/234) Updating a single resource record writes updates for all resource records, even if they did not change
* [#270](../pull/270) Added logging for DNSSEC operations
* [#239](../issues/239) Unsigned zones were not properly detected
* [#15](../issues/15) Allow to sort by owner on zone list page

**Bug-fixes:**
* [#194](../issues/194) Hide empty lines in UI created by pdnssec rectifty-zone
* [#181](../issues/181) dynamic_update.php missing soa serial increment
* [#209](../pull/209) Fix for permissions to edit a record
* [#217](../issues/217) Multiple masters not allowed when adding a new slave zone
* [#225](../pull/225) Allow to set charset and collation for MySQL
* [#127](../issues/127) Reverse DNS records are broken
* [#50](../issues/50) Content fields corrupt with double quotes
* Other fixes.

List of changes in this release:
https://github.com/poweradmin/poweradmin/issues?milestone=3&page=1&state=closed

**Configuration settings:**
* $db_layer - [PDO](http://php.net/manual/en/intro.pdo.php) will be now used by default for accessing DB

More about configuration variables:
https://github.com/poweradmin/poweradmin/wiki/Configuration-File

### Upgrading

### Updating instructions for 2.1.7:

1. Download latest tarball from GitHub
2. Backup old files, replace everything with content from downloaded file
3. From backup restore only inc/config.inc.php