Die Installation ist darauf ausgelegt ein öffentlich laufendes System aufzusetzen. Deshalb sind die Zugriffsrechte stark eingeschränkt und sind auf den User `vufind` eingestellt. Für die Entwicklung braucht man jedoch Zugriffsrechte für den eigenen User. Daher wird empfohlen folgendes Skript nach der Installation auszuführen:

    cd $VUFIND_HOME
    sudo chown -R $(id -un):$(id -gn) *.* .git config/ harvest/ import/ languages/ module/ packages/ solr/ tests/ themes/ util/ vendor/ local/*.* local/config

Außerdem muss in jedem Git-Repository unter $REPOSITORY/.git/config die URL von Origin durch `git@github.com:ubtue/$PROJECT.git` ersetzt werden (Bitte $PROJECT korrekt anpassen).