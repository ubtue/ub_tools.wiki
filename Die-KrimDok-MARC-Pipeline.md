## Einführung
Daten werden im MARC-21-Format von einem BSZ-FTP-Server heruntergeladen, auf verschiedenste Art manipuliert und dann in einen Solr-Index importiert.  Diese Prozesse sind mit Hilfe von diversen Bash- und Python-Skripten, welche als Cronjobs aufgeführt werden, automatisiert.

## Die MARC-Pipeline
Die "MARC-Pipeline" ist ein Bash-Skript in welchem die BSZ-Daten verschiedene Verarbeitungsphase durchlaufen.  Eine typische Phase besteht darin, dass MARC-Daten von einem Programm eingelesen werden, im Programm abgeändert werden und danach in eine neue MARC-Datei geschrieben werden.

## Beschreibung der Phasen (Stand 2.7.2020)
### Phase 0
Integritätscheck der vom BSZ gelieferten Daten.

### Phase 1
Hinzufügen der Lokaldaten zu den Titeldatensätzen

### Phase 38
Überprüfung der Integrität der Datensätze um Bugs in der Verarbeitung in der Pipeline zu finden

### Phase 39
Löschen von temporären Dateien, welche in der Pipeline erzeugt wurden
