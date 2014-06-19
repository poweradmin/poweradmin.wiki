### Upgrading

If you are upgrading from an older version, make sure you read the release notes for the version you want to upgrade to (and any intermediate version). If you don't, you will possibly end up with a nonworking Poweradmin - though it unlikely data has been crippled.

Release notes with release specific changes:

### Upgrading from 2.1.4

* [2.1.6](2.1.6#updating-instructions-for-215)
* [2.1.5](2.1.5#upgrading-from-214)

### Upgrading from 2.1.x

Two tables were added to the database between 2.1.3 and 2.1.4, those need to be created manually when upgrading. An example in MySQL is:

```sql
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
```

Upgrading from the 2.1.x releases shouldn't take anything more than just unpacking the files from the tarball and removing the install/ directory.

Of course, it doesn't hurt to make a backup of your PowerDNS database and the configuration file in inc/config.inc.php first.

### Upgrading from 2.0.0

If you are upgrading from Poweradmin version 2.0.0, there is one change you should be aware of right away: the configuration file.

In 2.1.0 the configuration file setup has changed. Instead of providing a single file that you should rename and edit to get Poweradmin running, you should copy the configuration file "inc/config-me.inc.php" to "inc/config.inc.php" and edit the latter. Because of this change, we will be able to add new features and configuration settings, provide you with a decent default and possibility to overide this decent default without immediately breaking your setup if you are upgrading. See the documentation for more details.

Apart from this, there are no changes that you should know beforehand.

### Upgrading from older versions

TBD