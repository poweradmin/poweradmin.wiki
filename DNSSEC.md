### Current support
**Note:** There's no real support in Poweradmin for DNSSEC record signing, key management and rollover.

2.1.7 version can only calculate the 'ordername' and 'auth' fields for a zone to comply with DNSSEC settings (zone rectification) and secure zone on it's creation. DNSSEC support was added to version 2.1.8 using an external tool (pdnssec), and version 2.1.9 uses pdnutil.

To enable it set `$pdnssec_use=true` in your configuration file (`inc/config.ing.php`).
There is requirement for external [pdnsutil](https://doc.powerdns.com/authoritative/dnssec/pdnsutil.html) utility which path ($pdnssec_command) by default is /usr/bin/pdnsutil.

**The pdnsutil application uses pdns.conf file, which must be accessible by www user.**
For example on Ubuntu, there is the www-data user, and to run pdnsutil you need the following:
1. `adduser www-data root`
2. `chmod 640 /etc/powerdns/pdns.conf`

**Note:** recommend version of PowerDNS for DNSSEC >= 4.x.x (Poweradmin 2.1.9)

### Related RFCs
Core specifications:
* [RFC 4033](http://tools.ietf.org/html/rfc4033) DNS Security Introduction and Requirements (DNSSEC-bis)
* [RFC 4034](http://tools.ietf.org/html/rfc4034) Resource Records for the DNS Security Extensions (DNSSEC-bis)
* [RFC 4035](http://tools.ietf.org/html/rfc4035) Protocol Modifications for the DNS Security Extensions (DNSSEC-bis)

Usage:
* [RFC 4398](http://tools.ietf.org/html/rfc4398) Storing Certificates in the Domain Name System (DNS)
* [RFC 4470](http://tools.ietf.org/html/rfc4470) Minimally Covering NSEC Records and DNSSEC On-line Signing
* [RFC 4509](http://tools.ietf.org/html/rfc4509) Use of SHA-256 in DNSSEC Delegation Signer (DS) Resource Records (RRs)
* [RFC 5155](http://tools.ietf.org/html/rfc5155) DNSSEC Hashed Authenticated Denial of Existence
* [RFC 6781](http://tools.ietf.org/html/rfc6781) DNSSEC Operational Practices, Version 2

Other:
* [RFC 2535](http://tools.ietf.org/html/rfc2535) Domain Name System Security Extensions
* [RFC 3833](http://tools.ietf.org/html/rfc3833) A Threat Analysis of the Domain Name System

### Links
* [The Internet Society Deploy360 Programme: DNSSEC](http://www.internetsociety.org/deploy360/dnssec/tools/)
* [Microsoft TechNet: Overview of DNSSEC](http://technet.microsoft.com/en-us/library/jj200221.aspx)
