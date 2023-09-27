grep -v "#" main.cf

prendi tutte le righe che non sono un commento, a volte invece di editare un file, è più facile ricrearlo, quindi ti salvi il template e fine


Un altro metodo è tramite il comando patch ed avendo un file diff del tipo
```ini
diff --git a/postfix/main.cf b/postfix/main.cf
index ada6912..6b2cc36 100644
--- a/postfix/main.cf
+++ b/postfix/main.cf
@@ -799,7 +799,7 @@ smtpd_tls_received_header = no
 ############################################################
 # Start MySQL from postfixwiki.org
 ############################################################
-relay_domains = $mydestination, lmdb:/etc/postfix/relay
+relay_domains = $mydestination
 relay_recipient_maps = lmdb:/etc/postfix/relay_recipients
 #virtual_alias_domains = 
 #virtual_alias_maps = lmdb:/etc/postfix/virtual
```

patch < pEdit.diff 


-------------------------------
nel container cambiare

maillog_file = /var/log/postfix.log
relayhost = 10.41.190.1
#forse non è necessario, ma meglio mettere un hostname configurato
myhostname suse1


nel server invece cambiare

#per accettare traffico dalla sottorete
+mynetworks = 168.100.189.0/28, 127.0.0.0/8, 10.0.0.0/8

#per ascoltare sulla rete virtual
+inet_interfaces = all

#sennò impazzisce se non vi è un nome valido
+myhostname = inuvolo.ovh


# LXC get ip
lxc info
