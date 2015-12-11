# Starten und Wechseln

Mit den Installations-Script können mehrere Instanzen von VuFind auf einem Computer installiert werden. Trotzdem können nicht mehrere Instanzen gleichzeitig ausgeführt werden. Um eine Instanz zu nutzen muss das Start-Script im Ordner der Instanz ausgeführt werden:

    $VUFIND_HOME/start-vufind.sh

Dieses Script beendet eine möglicherweise laufende Instanz und startet die ausgewählte Instanz (somit kann man dieses Script auch für einen restart nutzen, bei dem alle Konfigurationen neu eingelesen werden sollen).

Nachdem eine Instanz über das obenstehende Script gestartet wurde, kann auch das normale Start/Stop-Script von VuFind genutzt werden

    $VUFIND_HOME/vufind.sh [start|stop]