# Zotero Translation Server (ZTS)

siehe auch:
* https://github.com/ubtue/ub_tools/tree/master/docker/zts
* https://github.com/ubtue/ub_tools/tree/master/docker
* https://github.com/zotero/translation-server

derzeit auf ub28/CentOS

root für freigeschaltete user möglich über: `sudo su -`

KEIN Backup - dies müsste bei Bedarf separat beim ZDV angefordert werden. Allerdings haben wir bisher darauf verzichtet, da der Server bei Bedarf auch schnell wieder aufgesetzt ist.

Dort ist der docker container "zts" installiert, siehe ub_tools/docker/zts auf github.
Der "zts" Dienst ist in systemd registriert, siehe `/etc/systemd/system/zts.service` bzw `systemctl status zts`

ub_tools ist nicht installiert, bei Bedarf kann das Build-Skript aus ub_tools zts heruntergeladen und neu ausgeführt werden. Alternativ kann man sich im laufenden container anmelden und mittels git pull die translators aktualisieren, siehe zts README.