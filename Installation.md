# Installation
Für die Installation von IxTheo oder KrimDok muss ein Arbeitsverzeichnis gewählt werden, welches nicht `/usr/local/vufind` ($VUFIND_HOME) ist. In dieses Verzeichnis werden dann die Kopien von IxTheo und KrimDok in Unterordnern installiert.

Die notwendigen Scripts zur Installation von IxTheo und VuFind sind in diesem Repository unter `install` zu finden.

## Packetabhängigkeiten
Es gibt mehrere Abhängigkeiten, die über ein Packetmanagementsystem gelöst werden. Hiermit wird Apache2 als Webserver, ein MySQL-Server und die Programmiersprache PHP mit den nötigen Erweiterungen installiert. 

### Für CentOS7

    yum update
    yum install git mariadb httpd php php-devel php-intl php-ldap php-mysql php-xsl php-gd php-mbstring php-mcrypt java-*-openjdk-devel

### Für Ubuntu

    apt-get update
    apt-get -y install git apache2 mysql-server php5 php5-dev php-pear php5-json php5-ldap php5-mcrypt php5-mysql php5-xsl php5-intl php5-gd default-jdk
    a2enmod rewrite
    php5enmod mcrypt
    /etc/init.d/apache2 restart

## IxTheo
Durch das Ausführen folgenden Scripts wird im aktuellen Arbeitsverzeichnis ein Ordner `ixTheo` angelegt und alle Daten aus dem ixTheo-Repository installiert und konfiguriert:

    install-ixTheo.sh

Sollten die Konfigurationen, welche durch die Installations-Scripts erstellt worden sind, angepasst werden, so muss zuerst das Script angepasst werden und die Konfigurationen überschrieben werden:

    update-ixTheo.sh

Um die ixTheo-Installtion dann zu starten [geht es hier weiter](https://github.com/ubtue/ub_tools/wiki/Starten-und-Wechseln)

## KrimDok
Durch das Ausführen folgenden Scripts wird im aktuellen Arbeitsverzeichnis ein Ordner `KrimDok` angelegt und alle Daten aus dem KrimDok-Repository installiert und konfiguriert:

    install-krimDok.sh 

Sollten die Konfigurationen, welche durch die Installations-Scripts erstellt worden sind, angepasst werden, so muss zuerst das Script angepasst werden und die Konfigurationen überschrieben werden:

    update-krimDok.sh

Um die KrimDok-Installtion dann zu starten [geht es hier weiter](https://github.com/ubtue/ub_tools/wiki/Starten-und-Wechseln)

## ub_tools
Packetabhängigkeiten:

    yum install file-devel # for libmagic
    yum install pcre-devel # for libpcre
    yum install openssl-devel # for libcrypto
    yum install kyotocabinet-devel # for libkyotocabinet
