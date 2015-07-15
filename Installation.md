# Installation
Für die Installation von IxTheo oder KrimDok muss ein Arbeitsverzeichnis gewählt werden, welches nicht `/usr/local/vufind` ($VUFIND_HOME) ist. In dieses Verzeichnis werden dann die Kopien von IxTheo und KrimDok in Unterordnern installiert.

Die notwendigen Scripts zur Installation von IxTheo und VuFind sind in diesem Repository unter `install` zu finden.

## Packetabhängigkeiten
Es gibt mehrere Abhängigkeiten, die über ein Packetmanagementsystem gelöst werden. Hiermit wird Apache2 als Webserver, ein MySQL-Server und die Programmiersprache PHP mit den nötigen Erweiterungen installiert. 

### Für CentOS7

    yum update
    yum install git mariadb httpd php php-devel php-intl php-ldap php-mysql php-xsl php-gd php-mbstring php-mcrypt java-*-openjdk-devel

Es muss sichergestellt werden, dass das Modul `rewrite_module` unter `/etc/httpd/conf.modules/00-base.conf` aktiv ist (kein `#` am Anfang der Zeile).

### Für Ubuntu

    apt-get update
    apt-get -y install git apache2 mysql-server php5 php5-dev php-pear php5-json php5-ldap php5-mcrypt php5-mysql php5-xsl php5-intl php5-gd default-jdk
    a2enmod rewrite
    php5enmod mcrypt
    /etc/init.d/apache2 restart

## IxTheo

In Arbeit

## KrimDok

In Arbeit

## ub_tools
Packetabhängigkeiten:

    yum install file-devel # for libmagic
    yum install pcre-devel # for libpcre
    yum install openssl-devel # for libcrypto
    yum install kyotocabinet-devel # for libkyotocabinet
