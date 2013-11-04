Poweradmin 2.1.6 has just been released. It is available for download from [GitHub](https://github.com/downloads/poweradmin/poweradmin/poweradmin-2.1.6.tgz). I would like to thank everyone who contributed code or patches, reported bugs, tested snapshots.

### Changes since 2.1.5

This is primarily a bugfix release. You can find a summary of changes here?.

### Upgrading

### Updating instructions for 2.1.5:

1. Download latest tarball from [GitHub](https://github.com/downloads/poweradmin/poweradmin/poweradmin-2.1.6.tgz)
2. Backup old files, replace everything with content from downloaded file
3. From backup restore only inc/config.inc.php
4. Update database structure: 

MySQL:

    ALTER TABLE users MODIFY username VARCHAR(64) NOT NULL DEFAULT '0';
    ALTER TABLE users MODIFY password VARCHAR(128) NOT NULL DEFAULT '0';

PostgreSQL:

    ALTER TABLE users ALTER COLUMN username TYPE VARCHAR(64);
    ALTER TABLE users ALTER COLUMN password TYPE VARCHAR(128);

Please use [GitHub's issue tracker](https://github.com/poweradmin/poweradmin/issues) to report bugs or create new feature requests.
