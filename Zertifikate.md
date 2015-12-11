Für die Nutzung von HTTPS und SSL werden Zertifikate benötigt. Die Zertifikate müssen bei den Systemadministratoren oder den Entwicklern angefragt werden.

In der jeweiligen Konfigurationsdatei für die Installation ist zu finden, wo die Zertifikate abgelegt werden müssen. Dabei gibt es bis zu drei Angaben die berücksichtigt werden müssen:

<dl>
  <dt>`SSL_CERT`</dt>
  <dd>Das öffentliche Zertifikat</dd>
  <dt>`SSL_KEY`</dt>
  <dd>Der private Schlüssel des Zertifikats</dd>
  <dt>`SSL_CHAIN_FILE`</dt>
  <dd>Für die <a href="http://httpd.apache.org/docs/2.2/mod/mod_ssl.html#sslcertificatechainfile">SSLCertificateChainFile-Direktive</a> von Apache</dd>
</dl>