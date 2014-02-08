Extracted from the [discussion](https://groups.google.com/forum/#!topic/afnog-sse/slOLMAN1B2U) on our [mailing list](https://groups.google.com/forum/#!forum/afnog-sse).

### Operating system

* Users familiarity with environment (before and after course)
* Hardware support
* Ease of packages installation (assuming the package is available in normal repos)
* Ease of customisation
* Wide range of binary packages available (to meet unforeseen needs)
* Wide range of source packages available (harder to install than binary, but less effort to package)
* Availability of sufficiently modern versions of packages
* Long-term support viability (security updates and bug fixes)
* Quality of available software
* Bug fixes (response to bug reports)
* Virtualisation host support
* Availability of specific software used in SS-E

#### Grades

* +2: Excellent; no issues encountered
* +1: Good; some issues, but fewer than other options; package available in base repositories
* 0: Average; no more or fewer issues than other options; package available in EPEL/Universe
* -1: Poor; more issues than other options; package requires building from source, ports or RPM
* -2: Terrible; unworkable or massively inconvenient; ; package requires building a DEB

#### SS-E requirements

Specific packages that are required (or under consideration, or require customisations) for training SS-E. Lacking support for these may be a reason to choose a platform that's less than ideal for other reasons.

* [Apache, PHP and PHP-MySQL](http://www.ws.afnog.org/afnog2013/sse/#apache) - often problematic
* [HAproxy](http://www.ws.afnog.org/afnog2013/sse/#loadbalancing)
* [Exim with AUTH_RADIUS, CONTENT_SCAN, MYSQL, SASLAUTHD and SPF] (http://www.ws.afnog.org/afnog2013/sse/#exim) - often problematic
* [Dovecot with MySQL](http://www.ws.afnog.org/afnog2013/sse/#mail)
* [SquirrelMail](http://www.ws.afnog.org/afnog2013/sse/#webmailusingsquirrelmail)
* Could try [MailPile](mailpile.is) instead of SquirrelMail in future?
* [FreeRADIUS 2](http://www.ws.afnog.org/afnog2013/sse/#radius)
* [libvirt](http://www.ws.afnog.org/afnog2013/sse/#virtualization) (optional, maybe no practical)

#### Comparison spreadsheet

https://docs.google.com/a/aptivate.org/spreadsheet/ccc?key=0AjX4PdSQsGYMdDhDRGkyb3NqQUJBWWUyZGUwbmYtNVE#gid=0

### Future developments

#### Replace Squirrelmail with MailPile

New webmail system, like Gmail, in alpha, difficult to install.

#### Switch from Exim to Postfix

Exim is hard to use, most people don't need the extra flexibility, but it's a good teaching tool?

#### DNSSEC

How to we want to qualify its use?

#### RADIUS, LDAP/Active Directory, Kerberos

* ISPs and universities want RADIUS.
* Everyone including them wants LDAP.
* LDAP + Kerberos gives us passwordless token login between systems.
