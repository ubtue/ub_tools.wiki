Um einen neuen Server zu unterstützen muss eine neue Konfiguration angelegt werden. Dazu muss ub_tools installiert sein.

In dem Verzeichnis `/usr/local/ub_tools/install` liegen .conf-Dateien. Diese Konfigurationsdateien enthalten alle nötigen Informationen über den Server. Für jeden Server muss eine eigen Konfiguration angelegt werden. Die Datei `template.conf` enthält alle möglichen konfigurierbaren Felder und kann als Grundlage genutzt werden.

Dazu muss die `template.conf` kopiert werden und mit einem Namen versehen werden mit diesem Schema: `[ixtheo|krimdok]-[SERVER_NAME].conf`