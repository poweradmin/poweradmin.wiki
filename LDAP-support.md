LDAP configuration varies depending on the software you use.

## OpenLDAP
```
$ldap_use = true;
$ldap_uri = 'ldap://domaincontroller.example.com'; // Hostname, port number not required, use ldaps:// for SSL
$ldap_basedn = 'cn=users,dc=poweradmin,dc=org'; // The place where all users are stored
$ldap_binddn = 'cn=admin,dc=poweradmin,dc=org'; // Full DN of user which can do lookups
$ldap_bindpw = 'password'; // user password
$ldap_user_attribute = 'uid'; // filter attribute
$ldap_proto = 3;
```

## Active Directory
```
$ldap_use = false;
$ldap_uri = 'ldap://domaincontroller.poweradmin.org'; // Hostname
$ldap_basedn = 'ou=users,dc=poweradmin,dc=org'; // The place where all users are stored
$ldap_binddn = 'GROUP\lookupuser'; // System user
$ldap_bindpw = 'password'; // user password
$ldap_user_attribute = 'sAMAccountName';  // filter attribute
$ldap_proto = 3;
```

## Adding the user to PowerAdmin
Add a user to Poweradmin:

![](https://www.poweradmin.org/screenshots/pwa_ldap.png)

The same user should exist in the LDAP schema:

![](https://www.poweradmin.org/screenshots/openldap.png)
