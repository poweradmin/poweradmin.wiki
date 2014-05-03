#### Error: You are using an invalid top level domain
Set $dns_strict_tld_check = false; in your configuration file.

#### Error: Updating database... Unable to connect to the database server. Please report the problem to an Administrator.
If you get this error during installation on step 4, then it means that you don't have required MDB2 library on your system. Install it (e.g. on Ubnutu sudo apt-get install php-mdb2-driver-mysql) and then restart HTTP server.﻿

_Note: it's planned to remove dependency on MDB2 and use PDO which is included by default in descent PHP versions._
