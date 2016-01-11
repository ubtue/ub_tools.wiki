Für die Installation wird eine Konfigurationsdatei benötigt.
Es gibt schon Konfigurationen für bestimmte Server und Workstations:

- local, für Workstation
- ptah

Sollte keine passende Konfiguration existieren, muss diese erst [erstellt werden](https://github.com/ubtue/ub_tools/wiki/Installation---Konfigurationen-erstellen).

Sollte SSL unterstützt werden, so müssen vor der Installation von IxTheo die Zertifikate, die in der Konfiguration angegeben sind, an der angegebenen Stelle auf dem Server abgelegt werden. Der Ordner muss mit einer SELinux-Berechtigung versehen werden:

    semanage fcontext --add --type httpd_config_t "/path/to/certificates"
    restorecon -R "/path/to/certificates"

	CONFIG=local|ptah # Bitte eins wählen!
    git clone --recurse-submodules https://github.com/ubtue/ub_tools.git /tmp/ub_tools ; sudo /tmp/ub_tools/install/install.sh "/tmp/ub_tools/install/ixtheo-$CONFIG.conf"

Nach dem erfolgreichen Durchlaufen der Installation sollte IxTheo schon erreichbar sein. 

Start und Stop funktioniert per SystemD:

    systemctl start vufind.service

oder Upstart:

    service vufind start

Nach funktionierender Installation kann aufgeräumt werden:

    rm -Rf /tmp/ub_tools
