Für die Installation muss das IT-Abteilungslaufwerk der Universitätsbibliothek Tübingen unter `/mnt/ZE020150` gemountet werden. Hier befinden sich u.a. die nötigen Konfigurationsdateien für die Marc Pipeline.

## Paketabhängigkeiten
Es gibt mehrere Abhängigkeiten, die über ein Packetmanagementsystem gelöst werden. Hiermit wird Apache2 als Webserver, ein MySQL-Server und die Programmiersprache PHP mit den nötigen Erweiterungen installiert. 
Für Krimdok sind weiterhin `pdffonts` aus dem poppler-utils-Paket und `tesseract` und `tesseract-deu` sowie `leptonica` und `libwebp` notwendig. IxTheo benötigt die MariaDB-Client-Entwicklerbibliothek `mariadb-devel.x86_64` auf CentOS oder`libmariadbclient-dev` auf Ubuntu.

### Für CentOS 7

    yum install epel-release # needed for mawk 
    yum update
    yum install git mariadb mariadb-server httpd php php-devel php-mcrypt php-intl php-ldap php-mysql php-xsl php-gd php-mbstring php-mcrypt java-*-openjdk-devel mawk mod_ssl

    systemctl start mariadb.service
    mysql_secure_installation

    Folge den Anleitungen [hier](https://software.opensuse.org/download.htmlproject=security%3Ashibboleth&package=curl-openssl) um das `security:shibboleth` Repository zu konfigurieren.  (Dieses wird benötigt um später `libcurl-openssl-devel.x86_64` zu installieren.)

    # for ub_tools
    yum install clang # Für clang++
    yum install file-devel # für libmagic
    yum install pcre-devel # für libpcre
    yum install openssl-devel # für libcrypto
    yum install kyotocabinet-devel # für libkyotocabinet
    yum install tokyocabinet-devel # für libtokyocabinet
    yum install poppler-utils # für pdffonts
    yum install libwebp # für libtonica
    yum install mariadb-devel.x86_64
    yum install libxml2-devel.x86_64
    yum install libcurl-openssl-devel.x86_64
    yum install ant

`tesseract` und `leptonica` sind nicht Teil der der CentOS 7 Standardinstallation, können jedoch direkt von `pkgs.org` heruntergeladen werden und manuell mit `rpm` installiert werden. Für `tesseract-deu` steht derzeit nur eine Version für CentOS 6 zur Verfügung, die ebenfalls von `pkgs.org` heruntergeladen werden kann. Zur Integration in die `tesseract`-Installation muss die Datei `deu.traineddata` aus `/usr/share/tessdata` nach `/usr/share/tesseract/tessdata` verlinkt werden. Zur Vereinfachung finden sich die zu installierenden Pakete auch `ZE020150/IT-Abteilung/02_Projekte/11_KrimDok_neu/05_Pakete`.

Das Tool `iViaCore-mkdep` welches sich in `.../ub_tools/cpp/lib/mkdep` befindet muss vor der ersten Kompilation installiert werden.  Auf Serversystemen mit `make root_install` und Workstations mit `make install`.  Ohne dieses Tool im Pfad kann `ub_tools` sonst nicht übersetzt werden. 


Sollte es Probleme mit `php-mcrypt` geben, so gibt es [hier eine Anleitung](http://stackoverflow.com/questions/25919595/how-to-install-mcrypt-php-extension-on-centos-7-0-x64)

Es muss sichergestellt werden, dass das Modul `rewrite_module` aktiv ist (kein `#` am Anfang der Zeile):

    cat /etc/httpd/conf.modules/* | grep rewrite_module

MariaDB muss über `mysql_secure_installation` konfiguriert werden.

Für das automatische Einspielen von BSZ-Daten gibt es [hier eine Anleitung](https://github.com/ubtue/KrimDok/wiki/Automatisierte-Daten-Updates-vom-BSZ).

### Für Ubuntu

    apt-get update
    apt-get -y install clang
    apt-get -y install git apache2 mysql-server php5 php5-dev php-pear php5-json php5-ldap php5-mcrypt php5-mysql php5-xsl php5-intl php5-gd default-jdk
    a2enmod rewrite
    php5enmod mcrypt
    /etc/init.d/apache2 restart

    # for ub_tools
    apt-get -y install libmagic-dev libpcre3-dev libssl-dev libkyotocabinet-dev bsd-mailx libxml2-dev libmysql++-dev libmariadbclient-dev libcurl4-openssl-dev ant libtokyocabinet-dev

MySQL muss über `mysql_secure_installation` konfiguriert werden.

## IxTheo

Sollte eine Konfiguration schon existieren, wird die Installation so ausgeführt:

Die Installation funktioniert dann ganz einfach:

    git clone --recurse-submodules git@github.com:ubtue/ub_tools /tmp/ub_tools ; cd /tmp/ub_tools ; git pull ; cd - ; sudo /tmp/ub_tools/install/install.sh /tmp/ub_tools/install/ixtheo-[SERVER_NAME].conf

Es existieren bereits Konfigurationen für:

- local // Hier muss ein GitHub bekannter SSH-Schlüssel in `/root/.ssh/` vorhanden sein! 
- ptah

Nach dem erfolgreichen Durchlaufen der Installation sollte IxTheo schon erreichbar sein. Start und Stop funktioniert per SystemD:

    systemctl start vufind.service

oder Upstart:

    service vufind start

Nach funktionierender Installation kann aufgeräumt werden:

    rm -Rf /tmp/ub_tools

## KrimDok

Die Installation funktioniert dann ganz einfach. Sollte eine Konfiguration schon existieren, wird die Installation so ausgeführt:

    git clone --recurse-submodules git@github.com:ubtue/ub_tools /tmp/ub_tools ; cd /tmp/ub_tools ; git pull ; cd - ; sudo /tmp/ub_tools/install/install.sh /tmp/ub_tools/install/ixtheo-[SERVER_NAME].conf

Es existieren bereits Kofigurationen für:

- local
- sobek
- ub15

Nach dem erfolgreichen Durchlaufen der Installation sollte KrimDok schon erreichbar sein. Start und Stop funktioniert per SystemD:

    systemctl start vufind.service

oder Upstart:

    service vufind start

Nach funktionierender Installation kann aufgeräumt werden:

    rm -R /tmp/ub_tools

## Für die Entwicklung
Die Installation ist darauf ausgelegt ein öffentlich laufendes System aufzusetzen. Deshalb sind die Zugriffsrechte stark eingeschränkt und sind auf den User `vufind` eingestellt. Für die Entwicklung braucht man jedoch Zugriffsrechte für den eigenen User. Daher wird empfohlen folgendes Skript nach der Installation auszuführen:

    cd $VUFIND_HOME
    sudo chown -R $(id -un):$(id -gn) *.* .git config/ harvest/ import/ languages/ module/ packages/ solr/ tests/ themes/ util/ vendor/ local/*.* local/config

## Zertifikate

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

## Konfiguration für neuen Server

Um einen neuen Server zu unterstützen muss eine neue Konfiguration angelegt werden. Dazu muss dieses Repository geklont werden:

    git clone --recurse-submodules git@github.com:ubtue/ub_tools

In dem Verzeichnis `install` liegen .conf-Dateien. Diese Konfigurationsdateien enthalten alle nötigen Informationen über den Server. Für jeden Server muss eine eigen Konfiguration angelegt werden. Die Datei `template.conf` enthält alle möglichen konfigurierbaren Felder und kann als Grundlage genutzt werden.

Dazu muss die `template.conf` kopiert werden und mit einem Namen versehen werden mit diesem Schema: `[ixtheo|krimdok]-[SERVER_NAME].conf`

## Einrichten von erweiterten Fehlermeldungen per E-Mail 

Da, wenn Probleme bei den Cron-Jobs auftreten etc., zum Teil nur Emails an
Root versendet werden sollte mit Postfix eine E-Mail-Benachrichtigung eingerichtet werden:

    yum install postfix
    echo "root:           PROJEKT-team@ub.uni-tuebingen.de" >> /etc/aliases
    newaliases
    systemctl restart postfix.service

"PROJEKT" sollte durch "ixtheo" oder "krimdok" ersetzt werden.

Zum Testen der korrekten Konfiguration kann folgendes Kommando genutzt werden:

    echo "From root on $(hostname)." | mail -s "test message" root

## Installation von Piwik

Als `root`:

    $ yum install php-pdo php-ZendFramework-Db-Adapter-Pdo-Mysql
    $ cd && wget http://builds.piwik.org/piwik.zip && unzip piwik.zip

Piwik SQL Datenbank erzeugen (XXXXXXXX mit einem Kennwort ersetzen):

    $ mysql -u root -p
    MariaDB [(none)]> CREATE DATABASE piwik;
    MariaDB [(none)]> CREATE USER 'piwik'@'localhost' IDENTIFIED BY 'XXXXXXXX';
    MariaDB [(none)]> GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON piwik.* TO 'piwik'@'localhost';

Eine neue Apache-Config-Datei mit Namen `/etc/httpd/conf.d/piwik.conf` und Inhalt:

    Alias /piwik/ /usr/local/piwik/
    <Directory /usr/local/piwik>
      <IfModule !mod_authz_core.c>
        Order allow,deny
        Allow from all
      </IfModule>
      <IfModule mod_authz_core.c>
        Require all granted
      </IfModule>
      AllowOverride All
    </Directory>

muss angelegt werden.  Danach kann Apache mit `systemctl restart httpd.service` neu gestartet werden.

Außerdem müssen die Berechtigungen für den Piwik-Ordner und von SELinux angepasst werden:

    chown -R vufind:vufind "/usr/local/piwik"
    semanage fcontext --add --type httpd_sys_rw_content_t "/usr/local/piwik"
    restorecon -R "/usr/local/piwik"


Unter dem Administratoraccount von Piwik ist es möglich unter Administration -> Marketplace Plugins nachzuinstallieren. Hier bietet sich die Installation von `Security Info` an