## Usage

With any new installation the file `inc/config-defaults.inc.php` is distributed. You should not edit this file. If you do, it is very likely your changes will be overwritten with an upgrade. Instead, create the file "inc/config.inc.php" and set the variables you want to set there. Your changes will overwrite the defaults provided by us. This way, we are able to add new configuration options, including a good working default, without immediatelly breaking your configuration or requiring manual intervention.

## Variables

The following configuration variables are available:

**Database settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$db_host  | no default | The host to connect to for access to the database. |
$db_port | no default | The port to use for database connection. |
$db_user  | no default | The username to use to access the database. |	
$db_pass | no default | The password to use to access the database. |	
$db_name | no default | The name of the database of PowerDNS. |
$db_type | no default | The type of the database of PowerDNS. Poweradmin currently has support for 'mysql', 'mysqli', 'pgsql' and 'sqlite'. | mysqli - 2.1.5, sqlite (only 2.x) - 2.1.6
$db_charset | no default | The charset set which is used for communication with database (for example - 'utf8' for MySQL) | 2.1.8
$db_file | no default | Used only for SQLite, provide full path to database file | 2.1.6
$db_debug | false | Show all executed SQL queries (if true) | 2.1.6
$pdns_db_name | powerdns | Used for a separate database for PowerDNS (experimental feature) | 3.8.0

**API settings**
Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$pdns_api_url | no default | The endpoint for establishing a connection to the PowerDNS API. | 3.7.0 |
$pdns_api_key  | no default | The authentication key required for establishing a connection with the PowerDNS API. | 3.7.0 |

**Security settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$session_key | p0w3r4dm1n | The key used for session data encryption | 2.1.6
$password_encryption | "bcrypt" | The type of encryption used for keeping user passwords in database. Other possible values - md5, md5salt (compatible with WHMCS), argon2i, argon2id | 2.1.6
$password_encryption_cost | 12 | The algorithmic cost (needed for bcrypt) | 2.1.8

**Interface settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$iface_lang | en_EN | The language for the interface. |
$iface_enabled_languages | multiple* | Languages enabled in the interface. | 3.8.0
$iface_style | ignite | The CSS template to use as skin of web interface. See "style/" directory. If you want a dark theme, use 'spark'. |
$iface_templates | templates | The HTML templates to use for web interface. See "templates/" directory. | 2.2.3
$iface_rowamount | 10 | The maximum number of rows that should be shown (usefull if you have a large number of zones or records). | 
$iface_expire | 1800 | Session time-out in seconds. After this timeout, you are automagically logged out. | 	
$iface_zonelist_serial | false | Enable (true) or disable (false) display of zone's serial in the zone listing. |
$iface_zonelist_template | false | Enable (true) or disable (false) display of zone's template in the zone listing. |
$iface_title | Poweradmin | The title which is showed in header | 2.1.5
$iface_add_reverse_record | true | Displays a checkbox for adding a reverse record | 2.1.7
$iface_add_domain_record | true | Displays a checkbox for adding an A/AAAA record from the reverse zone view |
$iface_zone_type_default | MASTER | Default zone type when creating new zones | 2.1.9
$iface_zone_comments | true | Show or hide zone comments | 2.2.3
$iface_record_comments | false | Show or hide record comments | 3.9.0
$iface_index | cards | Interface display mode (cards or list) | 3.2.0
$iface_search_group_records | false | Group records by name and content in search results | 3.8.0
$iface_edit_show_id | true | Show or hide record ID in edit form | 3.9.0
$iface_edit_add_record_top | false | Add new record fields on top of the list | 3.9.0
$iface_edit_save_changes_top | false | Save changes button on top of the list | 3.9.0
$iface_migrations_show | false | Show or hide migrations in the menu (experimental) |

\* Default enabled languages: cs_CZ, de_DE, en_EN, fr_FR, it_IT, ja_JP, lt_LT, nb_NO, nl_NL, pl_PL, ru_RU, tr_TR, zh_CN

**DNS settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$dns_hostmaster | no default | The default emailaddress to use for the RP in the SOA record. For example: 'hostmaster.example.net'. |
$dns_ns1 | no default | The default primary nameserver. | 	
$dns_ns2 | no default | The default secondary nameserver. |  	
$dns_ns3 | no default | The third secondary nameserver. |  	
$dns_ns4 | no default | The fourth secondary nameserver. |  	
$dns_ttl | 86400 | The default TTL for records (in seconds of course). |
$dns_soa | 28800 7200 604800 86400 | SOA settings for refresh, retry, expire and minimum | 2.2.3
$dns_strict_tld_check | false | If enabled (true), allow  official TLD's only. | 
$dns_top_level_tld_check | false | Don't allow to create top level TLDs | 2.1.7
$dns_third_level_check | false | Don't allow to create third level domains | 2.1.7
$dns_txt_auto_quote | false | Automatically quote TXT records | 3.9.2

**Timezone settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$timezone | UTC | Set timezone (for php 5.1.0+). See http://www.php.net/manual/en/timezones.php for list of supported timezones. | 

**Logging settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$logger_type | null | Logger type (null, native) | 3.9.0
$logger_level | info | Logging level (debug, info, notice, warning, error, critical, alert, emergency) | 3.9.0
$syslog_use | false | Enable (true) or disable (false) logging of authentication attempts and other operations to syslog | 2.1.6
$syslog_ident | poweradmin | Specifies program name which is added to syslog message | 2.1.6
$syslog_facility | LOG_USER | Specifies what type of program is logging the message | 2.1.6
$dblog_use | false | Enable (true) or disable (false) logging to database | 3.2.0

**DNSSEC settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$pdnssec_use | false | Enable (true) or disable (false) DNSSEC support | 2.1.7
$pdnssec_debug | false | Enable debug for DNSSEC operations | 2.1.9  
$pdnssec_command | /usr/bin/pdnsutil | Full path to pdnsutil utility (will be deprecated in the future) | 2.1.7

**LDAP settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$ldap_use | false | Authenticate against directory service (LDAP/Active Directory) | 2.1.7
$ldap_debug | false | Enable debug for LDAP connection | 2.1.7
$ldap_uri | ldap://domaincontroller.example.com | LDAP URI | 2.1.7
$ldap_basedn | ou=users,dc=example,dc=com | The top level of the LDAP directory tree | 2.1.7
$ldap_search_filter | no default | Filter for LDAP search (examples below) | 2.1.7
$ldap_binddn | cn=admin,dc=example,dc=com | LDAP user | 2.1.7
$ldap_bindpw | some_password | password for LDAP user | 2.1.7
$ldap_user_attribute | uid | username attribute used in LDAP search filter | 2.1.7
$ldap_proto | 3 | LDAP protocol version | 2.1.7

LDAP search filter examples:
```
$ldap_search_filter = '(memberOf=cn=powerdns,ou=groups,dc=poweradmin,dc=org)';
$ldap_search_filter = '(objectClass=account)';
$ldap_search_filter = '(objectClass=person)(memberOf=cn=admins,ou=groups,dc=poweradmin,dc=org)';
$ldap_search_filter = '(cn=*admin*)';
```

**Other settings**

Variable | Default value | Description | Added in version
---------|---------------|-------------|-----------------
$display_stats | false | Displays the memory consumption and execution time of an application |
$experimental_edit_conflict_resolution | last_writer_wins | Controls how concurrent updates are handled (last_writer_wins, only_latest_version, 3_way_merge) |
$login_token_validation | true | Enable or disable login token validation | 3.9.0
$global_token_validation | true | Enable or disable global token validation | 3.9.0
$record_comments_sync | false | Enable bidirectional comment synchronization between A and PTR records | 3.9.0
