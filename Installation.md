# Installation
Für die Installation von IxTheo oder KrimDok muss ein Arbeitsverzeichnis gewählt werden, welches nicht `/usr/local/vufind` ($VUFIND_HOME) ist.

Die notwändigen Scripts sind in diesem Repository unter `install` zu finden.

## Erstmalige Installation
Es gibt Paketabhängigkeiten, die einmalig aufgelöst werden müssen:

>    install-vufind.sh -i

Danach muss das Datenbanksystem MySQL eingerichtet werden ([viele Hilfestellungen findet man hier](http://www.linuxhomenetworking.com/wiki/index.php/Quick_HOWTO_:_Ch34_:_Basic_MySQL_Configuration#.VY1Mdbxc_mE))

- MySQL-Service starten
- Anlegen des VuFind-Users
- Importieren der VuFind-Datenbank

## IxTheo
Durch das Ausführen folgenden Scripts wird im aktuellen Arbeitsverzeichnis ein Ordner `ixTheo` angelegt und alle Daten aus dem ixTheo-Repository installiert und konfiguriert:

>     install-ixTheo.sh

Sollten die Konfigurationen, welche durch die Installations-Scripts erstellt worden sind, angepasst werden, so muss zuerst das Script angepasst werden und die Konfigurationen überschrieben werden:

>     update-ixTheo.sh

Um die ixTheo-Installtion dann zu starten [geht es hier weiter](https://github.com/ubtue/ub_tools/wiki/Starten-und-Wechseln)

## KrimDok
Durch das Ausführen folgenden Scripts wird im aktuellen Arbeitsverzeichnis ein Ordner `KrimDok` angelegt und alle Daten aus dem KrimDok-Repository installiert und konfiguriert:

>     install-krimDok.sh 

Sollten die Konfigurationen, welche durch die Installations-Scripts erstellt worden sind, angepasst werden, so muss zuerst das Script angepasst werden und die Konfigurationen überschrieben werden:

>     update-krimDok.sh

Um die KrimDok-Installtion dann zu starten [geht es hier weiter](https://github.com/ubtue/ub_tools/wiki/Starten-und-Wechseln)