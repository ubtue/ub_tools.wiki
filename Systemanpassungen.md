# Anpassungen Mail-Forwarding
Auf den Servern sollte eine Weiterleitung für root eingerichtet werden.
Für postfix muss dafür in /etc/aliases eine Forwarding-Regel wie 
`root:           ixtheo-team@ub.uni-tuebingen.de`
hinzugefügt und die postfix Alias-DB mit `postalias /etc/aliases` aktualisiert werden.

Weiterhin ist es wichtig, den relayhost für postfix auf den ZDV-Mailserver zu setzen.
Hierfür ist der Eintrag `relayhost = [smtpserv.uni-tuebingen.de]` in  `/etc/postfix/main.cf` erforderlich.
