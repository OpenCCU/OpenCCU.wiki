Eine RaspberryMatic kann auch als LAN Gateway verwendet werden, um HM-Geräte in abgelegenen Bereichen erreichbar zu machen oder den DutyCycle zu senken.

# Hinweise
* Diese Betriebsart **funktioniert nicht** mit dem großen Funkmodul "**HM-RF-MOD**"!
* Der LAN-Gateway-Betrieb gilt nur für HM Classic, **HmIP wird nicht unterstützt**!
* Ein LAN Gateway sollte grundsätzlich per Netzwerk-Kabel ans Heimnetz angebunden sein, beim Betrieb via WLAN oder DLAN kann es zu Verbindungsstörungen mit der Zentrale kommen!
* Wie bei einem originalen LAN-Gateway wird keinerlei WebUI oder ähnliches beim Hochfahren im LAN-GW Modus in Betrieb genommen. 

# Einrichtung
1. SSH Zugang via WebUI freischalten (Systemsteuerung->Sicherheit->SSH)
2. Via SSH Zugang als Nutzer 'root' zur Konsole das folgende Kommando ausführen:

   ```touch /usr/local/HMLGW```

3. RaspberryMatic neustarten (ggf. `reboot` Befehl eingeben)

Danach sollte RaspberryMatic normal hochfahren, jedoch in der Ausgabezeile seiner Versionsnummer dann den String `LAN-GW Mode (<IP-Adresse>)` unter Angabe seiner IP-Adresse ausgeben. Diese IP-Adresse kann dann in der eigentlichen CCU bzw. im Haupt-RaspberryMatic bei der Einrichtung des LAN-Gateway angegeben werden.

# Rückkehr zu "Nicht-LAN-Gateway-Betrieb"
Möchte man RaspberryMatic nicht mehr im LAN-Gateway Modus betreiben muss man lediglich via SSH/SFTP die Datei `/usr/local/HMLGW` wieder löschen und RaspberryMatic neustarten. Danach sollte es dann im Normalen modus hochfahren und die WebUI dann wieder verfügbar sein.