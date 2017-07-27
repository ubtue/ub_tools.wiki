/usr/local/ub_tools:
* git pull
* make install

/usr/local/vufind:
* git pull
* git submodule update
* ./solr.sh restart (bei Schema Anpassungen)
* php util/cssBuilder.php (bei CSS Anpassungen, da compiled.css nicht committed wird)
* rm -r local/<ixtheo/relbib/krimdok>/cache/*