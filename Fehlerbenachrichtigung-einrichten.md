Im Ubuntu-Installer müssen folgende Optionen gesetzt werden:
- General type: Satellite system 
- System mail name: DNS Servername, z.B. sobek.ub.uni-tuebingen.de
- SMTP relay host: smtpserv.uni-tuebingen.de

Da, wenn Probleme bei den Cron-Jobs auftreten zum Teil nur Emails an
Root versendet werden, sollte mit Postfix eine E-Mail-Benachrichtigung eingerichtet werden:

	PROJECT=[ixtheo|krimdok] # Bitte eins wählen!
    yum install postfix
    echo "root:           $PROJEKT-team@ub.uni-tuebingen.de" >> /etc/aliases
    newaliases
    systemctl restart postfix.service

Zum Testen der korrekten Konfiguration kann folgendes Kommando genutzt werden:

    echo "From root on $(hostname)." | mail -s "test message" root
