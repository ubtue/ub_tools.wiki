Basisinstallation:
siehe [Installations-Skript CentOS](https://github.com/ubtue/ub_tools/blob/master/cpp/data/installer/scripts/install_centos_packages.sh)

Sollte es Probleme mit `php-mcrypt` geben, so gibt es [hier eine Anleitung](http://stackoverflow.com/questions/25919595/how-to-install-mcrypt-php-extension-on-centos-7-0-x64)

Es muss sichergestellt werden, dass das Modul `rewrite_module` aktiv ist (kein `#` am Anfang der Zeile):

    cat /etc/httpd/conf.modules.d/* | grep rewrite_module


[[Installation   IxTheo]]

[[Installation   KrimDok]]