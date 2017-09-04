# Zotero Translation Server (ZTS)

siehe auch: https://github.com/zotero/translation-server

derzeit auf ub28/CentOS

root für freigeschaltete user möglich über: `sudo su -`

KEIN Backup - dies müsste bei Bedarf separat beim ZDV angefordert werden. Allerdings haben wir bisher darauf verzichtet, da der Server bei Bedarf auch schnell wieder aufgesetzt ist.

Der ZTS läuft in einem docker-container. Docker hat ein eigenes Web-Repository für Pakete und installiert + verwaltet den ZTS selbständig, sofern Docker mit den richtigen Parametern gestartet wird. Daher muss der ZTS nicht separat als Anwendung installiert werden, sondern lediglich Docker:

`yum install docker`

Docker muss dann mit den richtigen Startparametern für systemd registriert werden. 
Dazu erstellt man die Datei `/etc/systemd/system/zotero.service` mit folgendem Inhalt:

    [Unit]
    Description=Zotero Translation Server
    Documentation=https://github.com/zotero/translation-server
    After=docker.service
    Requires=docker.service
    
    [Service]
    Type=simple
    ExecStart=/usr/bin/docker run --rm -p 1969:1969 zotero/translation-server
    
    [Install]
    WantedBy=multi-user.target

Im Anschluss führt man `systemctl enable zotero` aus. Dieser Befehl legt in `/etc/systemd/system/multi-user.target.wants` ein symlink auf die o.g. Datei an.

Der Dienst kann dann mittels `systemctl start zotero` gestartet werden bzw. wird beim neu booten der Maschine auch automatisch gestartet. 

Hinweis: Durch den Startparameter --rm initialisiert Docker bei jedem Start den container neu. Somit werden also auch updates für den ZTS automatisch installiert.