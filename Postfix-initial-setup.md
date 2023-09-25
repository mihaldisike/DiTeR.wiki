```
diff --git a/aliases b/aliases
index 0a1abc7..80b357d 100644
--- a/aliases
+++ b/aliases
@@ -4,7 +4,6 @@
 # >> NOTE >>      after this file is updated for any changes
 # >>>>>>>>>>      to show through to sendmail.
 #
-
 # It is probably best to not work as user root and redirect all
 # email to "root" to the address of a HUMAN who deals with this
 # system's problems. Then you don't have to check for important
@@ -13,65 +12,60 @@
 # root-account, but also forwared to the user "joe".
 #root:		joe, \root
 
+root:	darkwah.is@inuvolo.com
 # Basic system aliases that MUST be present.
 postmaster:	root
 mailer-daemon:	postmaster
-
 # amavis
 virusalert:	root
-
 # General redirections for pseudo accounts in /etc/passwd.
 administrator:	root
-daemon:		root
-lp:		root
-news:		root
-uucp:		root
-games:		root
-man:		root
-at:		root
+daemon:	root
+lp:	root
+news:	root
+uucp:	root
+games:	root
+man:	root
+at:	root
 postgres:	root
-mdom:		root
-amanda:		root
-ftp:		root
-wwwrun:		root
-squid:		root
-msql:		root
-gnats:		root
-nobody:		root
+mdom:	root
+amanda:	root
+ftp:	root
+wwwrun:	root
+squid:	root
+msql:	root
+gnats:	root
+nobody:	root
 # "bin" used to be in /etc/passwd
-bin:		root
-
+bin:	root
 # Further well-known aliases for dns/news/ftp/mail/fax/web/gnats.
 newsadm:	news
 newsadmin:	news
-usenet:		news
-ftpadm:		ftp
+usenet:	news
+ftpadm:	ftp
 ftpadmin:	ftp
 ftp-adm:	ftp
 ftp-admin:	ftp
 hostmaster:	root
-mail:		postmaster
+mail:	postmaster
 postman:	postmaster
 post_office:	postmaster
 # "abuse" is often used to fight against spam email
-abuse:		postmaster
-spam:		postmaster
-faxadm:		root
+abuse:	postmaster
+spam:	postmaster
+faxadm:	root
 faxmaster:	root
 webmaster:	root
 gnats-admin:	root
 mailman:	root
 mailman-owner:	mailman
-
 # mlmmj needs only one alias to function; this is with a mailinglist in
 # /var/spool/mlmmj/myownlist (remember full path):
 # myownlist: "| /usr/bin/mlmmj-recieve -L /var/spool/mlmmj/myownlist"
-
 # Majordomo can be used to have mailinglists on your site.
 #majordomo:		"|/usr/lib/majordomo/wrapper majordomo"
 #owner-majordomo:	root,
 #majordomo-owner:	root,
-
 # sample entry for a majordomo mailing-list called "test"
 # read /usr/doc/packages/majordomo/README.linux for more information
 # replace "test" with a new name and put the administrator into
@@ -88,4 +82,3 @@ mailman-owner:	mailman
 # if you have bulk_mailer installed, you can replace the above
 # "test-outgoing" line with the following:
 #test-outgoing:		"|/usr/bin/bulk_mailer owner-test@host.com /var/lib/majordomo/lists/test"
-#
diff --git a/aliases.lmdb b/aliases.lmdb
index e10aa9c..b32fa79 100644
Binary files a/aliases.lmdb and b/aliases.lmdb differ
diff --git a/postfix/main.cf b/postfix/main.cf
index bb233ac..658b990 100644
--- a/postfix/main.cf
+++ b/postfix/main.cf
@@ -710,7 +710,7 @@ masquerade_exceptions = root
 mydestination = $myhostname, localhost.$mydomain
 myhostname = localhost
 mynetworks_style = subnet
-relayhost = 
+relayhost = [seisho.us]
 
 alias_maps = lmdb:/etc/aliases
 canonical_maps = lmdb:/etc/postfix/canonical
@@ -741,9 +741,9 @@ smtpd_recipient_restrictions = permit_mynetworks,reject_unauth_destination
 ############################################################
 # SASL stuff
 ############################################################
-smtp_sasl_auth_enable = no
+smtp_sasl_auth_enable = yes
 smtp_sasl_security_options = 
-smtp_sasl_password_maps = 
+smtp_sasl_password_maps = lmdb:/etc/postfix/sasl_passwd
 smtpd_sasl_auth_enable = no
 # cyrus   : smtpd_sasl_type = cyrus
 #           smtpd_sasl_path = smtpd
@@ -819,3 +819,6 @@ virtual_alias_maps = lmdb:/etc/postfix/virtual
 #debug_peer_list = example.com
 #debug_peer_level = 3
 
+smtpd_enforce_tls = no
+smtpd_tls_security_level = 
+smtp_tls_security_level = 
diff --git a/postfix/master.cf b/postfix/master.cf
index 055dc2b..dc00c67 100644
--- a/postfix/master.cf
+++ b/postfix/master.cf
@@ -164,4 +164,3 @@ postlog   unix-dgram n  -       n       -       1       postlogd
 #dovecot   unix  -       n       n       -       -       pipe
 #  flags=DRhu user=vmail:vmail argv=/usr/lib/dovecot/deliver -d ${recipient}
 #
-tlsmgr    unix  -       -       n       1000?   1       tlsmgr
diff --git a/postfix/sasl_passwd b/postfix/sasl_passwd
index 3e54c0c..b82bc0f 100644
--- a/postfix/sasl_passwd
+++ b/postfix/sasl_passwd
@@ -1,3 +1,4 @@
+[seisho.us]	spammer@seisho.us:mjsydiTODNmDLTUqRIZY
 # sasl_passwd
 # Syntax:
 # domain	username:password
diff --git a/postfix/sasl_passwd.lmdb b/postfix/sasl_passwd.lmdb
index 5484944..906365d 100644
Binary files a/postfix/sasl_passwd.lmdb and b/postfix/sasl_passwd.lmdb differ
diff --git a/postfix/sender_canonical b/postfix/sender_canonical
index 4813e23..c0fe84c 100644
--- a/postfix/sender_canonical
+++ b/postfix/sender_canonical
@@ -6,3 +6,4 @@
 # RECIPIENT address user@ugly.domain.
 # See man 5 canonical,  /etc/postfix/canonical or
 # /etc/postfix/sample-canonical.cf for more details
+
diff --git a/postfix/sender_canonical.lmdb b/postfix/sender_canonical.lmdb
index 5484944..2dc840e 100644
Binary files a/postfix/sender_canonical.lmdb and b/postfix/sender_canonical.lmdb differ
diff --git a/postfix/virtual b/postfix/virtual
index 96390fe..02443fb 100644
--- a/postfix/virtual
+++ b/postfix/virtual
@@ -322,3 +322,4 @@
 #        New York, NY 10011, USA
 # 
 #                                                                     VIRTUAL(5)
+
diff --git a/postfix/virtual.lmdb b/postfix/virtual.lmdb
index 2dc840e..3744920 100644
Binary files a/postfix/virtual.lmdb and b/postfix/virtual.lmdb differ
diff --git a/sysconfig/postfix b/sysconfig/postfix
index bb56614..4502390 100644
--- a/sysconfig/postfix
+++ b/sysconfig/postfix
@@ -12,7 +12,7 @@
 # You may also specify an alternate port number, e.g.
 # relay.example.com:26 or [relay.example.com]:26 to prevent MX lookups.
 #
-POSTFIX_RELAYHOST=""
+POSTFIX_RELAYHOST="[seisho.us]"
 
 ## Type:        string
 ## Default:     ""
@@ -366,7 +366,7 @@ POSTFIX_SMTP_AUTH_SERVICE="cyrus"
 # you have to edit /etc/postfix/sasl_passwd and call
 # /usr/sbin/config.postfix afterwards
 #
-POSTFIX_SMTP_AUTH="no"
+POSTFIX_SMTP_AUTH="yes"
 
 ## Type:        string
 ## Default:     ""
```