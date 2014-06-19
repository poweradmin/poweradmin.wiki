### Upgrading

If you are upgrading from an older version, make sure you read the release notes for the version you want to upgrade to (and any intermediate version). If you don't, you will possibly end up with a nonworking Poweradmin - though it unlikely data has been crippled.

Release notes with release specific changes:

* [2.1.6](2.1.6#updating-instructions-for-215)
* [2.1.5](2.1.5#upgrading-from-214)

### Upgrading from 2.1.x

Two tables were added to the database between 2.1.3 and 2.1.4, those need to be created manually when upgrading. An example in MySQL is:

    CREATE TABLE zone_templ (
    id int(11) NOT NULL auto_increment,
    name varchar(128) NOT NULL,
    descr varchar(1024) NOT NULL,
    owner int(11) NOT NULL,
    PRIMARY KEY (id)
    );

    CREATE TABLE zone_templ_records (
    id int(11) NOT NULL auto_increment,
    zone_templ_id int(11) NOT NULL,
    name varchar(255) NOT NULL,
    type varchar(6) NOT NULL,
    content varchar(255) NOT NULL,
    ttl int(11) NOT NULL,
    prio int(11) NOT NULL,
    PRIMARY KEY (id)
    );

Other than that, this release doesn't introduce any new functionality and upgrading from the 2.1.x releases shouldn't take anything more than just unpacking the files from the tarball and removing the install/ directory.

Of course, it doesn't hurt to make a backup of your PowerDNS database and the configuration file in inc/config.inc.php first.
