## Einführung
Daten werden im MARC-21-Format von einem BSZ-FTP-Server heruntergeladen, auf verschiedenste Art manipuliert und dann in einen Solr-Index importiert.  Diese Prozesse sind mit Hilfe von diversen Bash- und Python-Skripten, welche also Cronjobs aufgefrührt werdenn, automatisiert.

## Die MARC-Pipeline
Die "MARC-Pipeline" ist ein Bash-Skript in welchem die BSZ-Daten verschiedene Verarbeitungsphase durchlaufen.  Eine typische Phase besteht darin, dass MARC-Daten von einem Programm eingelesen werden, im Programm abgeändert werden und danach in eine neue MARC-Datei geschrieben werden.

## Beschreibung der Phasen (Stand 26.4.2018)
### Phase 1
Hier wenden wir unsere Eigententwicklung `marc_filter` an. `marc_filter` macht hier folgendes:
* entfernt Datensätze die "mtex" im Unterfel 935$a enthalten
* entfernt Sorierzeichen aus den Titelfeldern
* entfernt blmsh Subject Heading Terms
* behebt Probleme bei der Groß- bzw. Kleinschreibung von wenigen, lokalen Schlagworten
### Phase 2
Entfernen von Normdatensätzen, die nicht von unseren Titelsätzen referenziert werden.
