Für Produktivsysteme muss sichergestellt werden, dass die Anforderungen der aktuellen Datenschutzerklärung eingehalten werden. Z.B. muss logrotate so eingerichtet werden, dass Logdaten nach spätestens 90 Tagen gelöscht werden.

/etc/logrotate.d/httpd => "maxage 90" einfügen

Außerdem kann es sich aus Gründen der Suchmaschinenoptimierung + Benutzerfreundlichkeit lohnen, mod_deflate zu verwenden.

> AddOutputFilterByType DEFLATE text/html text/css text/javascript text/xml application/javascript application/xml

(XML für Sitemaps)

Zusätzlich sollte pro VirtualHost ein AliasMatch für die zutreffende robots.txt eingerichtet werden:
AliasMatch ^/robots.txt$ /usr/local/vufind/public/robots/ixtheo.txt