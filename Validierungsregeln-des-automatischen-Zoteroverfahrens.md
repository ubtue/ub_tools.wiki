# Interne Standardvalidierung
Bei jedem Datensatz werden folgende Regeln immer geprüft:<br />
* Das Felder die Kontrollfelder 001, 003, und 007 vorhanden sind.
* Das das Unterfeld 245$a existiert.
* Das entweder ein 100er Feld oder ein 700er Feld existiert. (Beide sind auch zulässig.)
* Das, falls ein 655er Feld existiert es die Unterfelder a, 0, 0, und 2 hat.

# Anwenderkonfigurierbare Validierung
In unserem Interface können 4 Arten von Regeln für das Vorhandensein von MARC-Unterfeldern angelegt werden.  Zeitenschriftenspezifische und für alle Zeitschriften geltende.  Beide Arten von Regeln können entweder nur für Rezensionsartikel oder für alle Artikelarten gelten.<br />
Beim Validieren wird dann wie folgt vorgegangen:<br />