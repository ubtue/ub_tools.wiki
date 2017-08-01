/usr/local/ub_tools:
* git pull
* make install

/usr/local/vufind:
* git pull
* git submodule update
* ./solr.sh restart (bei Schema Anpassungen oder Java Updates)
* php util/cssBuilder.php (bei CSS Anpassungen, da compiled.css nicht committed wird)
  * Hinweis: Funktioniert nicht, wenn [System]->available in der vufind Konfiguration deaktiviert ist
* rm -r local/<ixtheo/relbib/krimdok>/cache/*