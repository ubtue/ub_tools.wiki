Eingeloggte Anwender können bei IxTheo in ihrem Account spezifizieren bei welchen Zeitschriften sie über im IxTheo new recherchierbare Artikel informiert werden wollen.  Dies geschieht mittels eines Programs namens _new_journal_alert_ welches mit einem Cronjob einmal täglich um 22 Uhr für IxTheo und um 22:30 Uhr für RelBib ausgeführt wird.
Die Auswahl der Artikel erfolgt pro Anwender und Zeitschrift mit der Solr-Abfrage
<code>
superior_ppn: ZeitschriftsPPN AND last_modification_time:{ LastModificationTime TO *} AND year:[YearMin TO YearCurrent]
</code>
wo _YearMin_ das jetzige Jahr-2 und _YearCurrent_ das jetzige Jahr sind. _last_modification_time_ wird, wo vorhanden, aus den ersten 8 Zeichen des MARC-Feldes 005 extrahiert ([Libary of Congress Dokumentation für das MARC 21 005 Feld](https://www.loc.gov/marc/authority/ad005.html)).
Für Artikel für die einmal eine Benachrichtigung verschickt wurde wird nie wieder eine Benachrichtigung an die gleiche Person verschickt.