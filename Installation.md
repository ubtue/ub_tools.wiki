Für die Installation muss das IT-Abteilungslaufwerk der Universitätsbibliothek Tübingen unter `/mnt/ZE020150` gemountet werden. Hier befinden sich u.a. die nötigen Konfigurationsdateien mit den Passwörtern für die Marc Pipeline.

## Basisinstallation
Es gibt mehrere Abhängigkeiten, die über ein Packetmanagementsystem gelöst werden. Hiermit wird Apache2 als Webserver, ein MySQL-Server und die Programmiersprache PHP mit den nötigen Erweiterungen installiert. 

- [CentOS 7](https://github.com/ubtue/ub_tools/wiki/Installation---CentOS-7)
- [Ubuntu](https://github.com/ubtue/ub_tools/wiki/Installation---Ubuntu)

## Hauptinstallation
IxTheo und KrimDok basieren auf der Open-Source-Suchmaschine VuFind. Für den Betrieb von IxTheo oder KrimDok kommt ub_tools als Basis zum Einsatz. Diese Sammlung von Programmen stellt alle Werkzeuge bereit um die Aktualisierung der Bestände und einige spezielle Features von IxTheo und KrimDok bereit zu stellen. Bei der Installation von IxTheo oder KrimDok wird ub_tools automatisch mit installiert.

- [IxTheo](https://github.com/ubtue/ub_tools/wiki/Installation---IxTheo)
- [KrimDok](https://github.com/ubtue/ub_tools/wiki/Installation---KrimDok)

Unter Umständen können bei der Installation Fehler auftreten, die auf das Fehlen von Zertifikaten hinweisen. Dann müssen noch die [Zertifikate eingerichtet werden](https://github.com/ubtue/ub_tools/wiki/Zertifikate). Ein [Neustart der Applikation](https://github.com/ubtue/ub_tools/wiki/Starten-und-Wechseln) sollte danach genügen.

Um Fehlermeldungen der Marc-Pipeline im laufenden Betrieb zu bekommen, sollten [Anpassungen an den E-Mail-Einstellungen](https://github.com/ubtue/ub_tools/wiki/Fehlerbenachrichtigung-einrichten) vorgenommen werden.

Zuletzt müssen alle Tools noch gebaut und in IxTheo oder KrimDok installiert werden:

    cd /usr/local/ub_tools
    make
    make root_install

Für das automatische Einspielen von BSZ-Daten gibt es [hier eine Anleitung](https://github.com/ubtue/KrimDok/wiki/Automatisierte-Daten-Updates-vom-BSZ).

[Für Entwickler](https://github.com/ubtue/ub_tools/wiki/F%C3%BCr-Entwickler) gibt es noch ein paar Schritte zu tun.