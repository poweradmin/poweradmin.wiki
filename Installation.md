### Install Poweradmin

Installing Poweradmin is fairly easy. Make sure your server meets all the requirements. If you are all set, run the installer.

### Requirements

Poweradmin has these requirements:

* [PowerDNS](http://www.powerdns.com), versions 2.1 through 2.9.20 have been reported to work, version 2.9.20 has been tested, newer version should work, older versions probably as well.
* [MySQL](http://www.mysql.com) or [PostgreSQL](http://www.pgsql.com). Several versions of both MySQL 4 and 5 have been reported to work, 5.0.32 has been tested.
* A webserver. [Apache](http://www.apache.org) 2.2.3 has been tested.
* [PHP](http://www.php.net). At least version 4.2.1. Version 5.2.0 has been tested, other version have been reported to work as well. It needs the mysql or pgsql extension.
* [session](http://php.net/manual/en/book.session.php), [gettext](http://php.net/manual/en/book.gettext.php), [mcrypt](http://php.net/manual/en/book.mcrypt.php) PHP modules.
* [PEAR](http://pear.php.net) and its packages [PEAR::MDB2](http://pear.php.net/package/MDB2) (2.4.1 has been tested) and [PEAR::MDB2_Driver_mysql](http://pear.php.net/package/MDB2_Driver_mysql/) (version 1.4.0 has been tested) or [PEAR::MDB2_Driver_pgsql](http://pear.php.net/package/MDB2_Driver_pgsql/).
* [GNU gettext](http://www.gnu.org/software/gettext/) should be installed. Version 0.16.1 has been tested.

### Installation steps (using the installer)

Using the installer is the recommended way of installing Poweradmin.

* Before actually installing Poweradmin, create a backup of your current PowerDNS database. The installer also expects you to have never ran Poweradmin before, or that you want to overwrite the Poweradmin part of the database. If you have had Poweradmin running before, any data in the following tables will be destroyed: perm_items, perm_templ, perm_templ_items, users and zones. This installer will, of course, not touch the data in the PowerDNS tables of the database. However, it is recommended that you create a backup of your database before proceeding. Better safe than sorry.
* After you have [downloaded](http://www.poweradmin.org/download.html) the Poweradmin package from the website, unpack it in the web directory you want it run it from. 
* Point your browser to the install directory, e.g. http://example.net/poweradmin/install, and follow the instructions on the screen.
* Finally, remove the _install/_ directory from the Poweradmin directory.
* Point your browser to http://example.net/poweradmin/ and login using the username "admin" and the password you have provided during the installation process.

### Installation steps (manually)

Doing a manual installation is not recommended.

* Before actually installing Poweradmin, create a backup of your current PowerDNS database. Better safe than sorry.
* After you have [downloaded](http://www.poweradmin.org/download.html) the Poweradmin package from the website, unpack it in the web directory you want it run it from. 
* Add a SQL user for the PowerDNS database that is granted SELECT, INSERT, DELETE, UPDATE and CREATE actions.
* Import the Poweradmin database structure into the PowerDNS database. The database structure is available in the [sql/ directory](https://github.com/poweradmin/poweradmin/tree/master/sql).
* Create a configuration. Copy "inc/config-me.inc.php" to "inc/config.inc.php" and provide all required values.
* Remove the "install/" directory from the Poweradmin directory.
* Point your browser to the web interface. You should be able to login using the username "admin" and password "admin".
* First thing to do is to change the password of the user "admin".

### Upgrading

If you are upgrading from an older version, make sure you read the release notes for the version you want to upgrade to (and any intermediate version). If you don't, you will possibly end up with a nonworking Poweradmin - though it unlikely data has been crippled.

Release notes with release specific changes:

* 2.0.0: ReleaseNotes/2.0.0 release notes
* 2.1.0: ReleaseNotes/2.1.0 release notes
* 2.1.1: ReleaseNotes/2.1.1 release notes
* 2.1.2: ReleaseNotes/2.1.2 release notes
* 2.1.3: ReleaseNotes/2.1.3 release notes
* 2.1.4: ReleaseNotes/2.1.4 release notes
* 2.1.5: ReleaseNotes/2.1.5 release notes
