## Einführung
Daten werden im MARC-21-Format von einem BSZ-FTP-Server heruntergeladen, auf verschiedenste Art manipuliert und dann in einen Solr-Index importiert.  Diese Prozesse sind mit Hilfe von diversen Bash- und Python-Skripten, welche als Cronjobs aufgeführt werden, automatisiert.

## Die MARC-Pipeline
Die "MARC-Pipeline" ist ein Bash-Skript in welchem die BSZ-Daten verschiedene Verarbeitungsphase durchlaufen.  Eine typische Phase besteht darin, dass MARC-Daten von einem Programm eingelesen werden, im Programm abgeändert werden und danach in eine neue MARC-Datei geschrieben werden.

## Beschreibung der Phasen (Stand 26.4.2018)
### Phase 1
Hier wenden wir unsere Eigententwicklung `marc_filter` an. `marc_filter` macht hier folgendes:
* entfernt Datensätze die "mtex" im Unterfeld 935$a enthalten
* entfernt 856 Felder mit Selbstreferenzen (zeigen auf den IxTheo)
* entfernt Sortierzeichen aus den Titelfeldern
* entfernt blmsh Subject Heading Terms
* behebt Probleme bei der Groß- bzw. Kleinschreibung von wenigen, lokalen Schlagwörtern

### Phase 2
Umschreiben von Autoren und standartisierten Schlüsselworten in den Titledaten mit Hilfe der Normdaten

### Phase 3
Extraktion von Schlüsselwortübersetzungen und Erzeugen von Übersetzungsdateien für das VuFind-Interface

### Phase 4
Anreichern von Normdaten mit Schlüsselwortübersetzungen

### Phase 5
Kombinieren der Print- und Online-Datensätze von übergeordneten Werken

### Phase 6
Erzeugen der Key-Value-Datenbanken für die Duplikaterkennungsheuristik

### Phase 7
Querverlinkung von Print- und Online-Versionen von Zeitschriftenartikeln

### Phase 8
Normalisierung von URLs in 855$u-Feldern

### Phase 9
Verknüpfung von übergeordneten Werken mit ihren untergeordneten Werken und markieren von Werken, die abonniert werden können.

### Phase 10
Extraktion von Normdatenübersetzungen

### Phase 11
Einfügen von Autorsynonymen aus Normdaten in Titeldatensätzen

### Phase 12
Kennzeichnen von Datensätzen, die Artikelsammlungen darstellen

### Phase 13
Anreicherung von untergeordneten Werken mit den ISSNs und ISBNs ihrer übergeordneten Werke

### Phase 14
Extraktion von Schlagworten aus den Titeln

### Phase 15
Markieren von elektronischen Datensätzen

### Phase 16
Anreicherung von Titelsätzen, die Bibelstellen referenzieren

### Phase 17
Verschieben der IxTheo-Notationen von Lokalfeldern nach 652$a

### Phase 18
Umbenennung der 689$A-Unterfelder in 689$q

### Phase 19
Anreicherung von IxTheo-Notationen mittels Abbildung von DDC- und RVK-Notationen

### Phase 20
Anreicherung von Titeldatensynonymen durch Normdateneinträge

### Phase 21
Füllen von fehlenden 773$a-Unterfeldern (Titel von übergeordneten Werken)

### Phase 22
Markieren von zusätzlichen RelBib-relevanten Titelsätzen

### Phase 23
Erzeugen eines einheitlichen Sortierjahres in den Titeldaten

### Phase 24
Anreicherung der Titelsätze mit Referenzen aus Hinweissätzen

### Phase 25
Markieren von Titelsätzen von Objekten, die in Tübingen verfügbar sind

### Phase 26
Markieren von Datensätzen, die zu einem Subsystem gehören (aktuell nur RelBib)

### Phase 27
Markieren von Titelsätzen, die Kandidaten für PDA sind

### Phase 28
Export der Subsystem-Tags in die VuFind-SQL-Datenbank

### Phase 29
Überprüfung der Integrität der Datensätze um Bugs in der Verarbeitung in der Pipeline zu finden

### Phase 30
Löschen von temporären Dateien, welche in der Pipeline erzeugt wurden
