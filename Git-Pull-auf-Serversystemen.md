/usr/local/ub_tools:
* git pull
* make install

/usr/local/vufind:
* git pull
  * bei merge werden mehrere Schritte  automatisch ausgeführt ([siehe git hooks](https://github.com/ubtue/tuefind/tree/master/git-config/hooks)), z.B.:
    * Aktualisieren der solr und solrmarc Konfiguration (+Solr-Neustart)
    * VuFind-Cache leeren
* php util/cssBuilder.php (bei CSS Anpassungen, da compiled.css nicht committed wird)
  * Hinweise:
    * Funktioniert nicht, wenn [System]->available in der vufind Konfiguration deaktiviert ist
    * Soll potenziell geändert werden => Die VuFind-Entwickler machen dies immer während der Entwicklung und committen dann direkt die entstandenen CSS-Dateien mit. Wir überlegen ob wir dies in Zukunft für die TueFind-Themes ebenfalls machen.