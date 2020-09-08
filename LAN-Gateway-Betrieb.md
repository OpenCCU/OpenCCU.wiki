RaspberryMatic kann man prinzipiell auch als reiner _BidCos LAN-Gateway_ betrieben und somit an eine CCU oder anderes RaspberryMatic angebunden werden um so die Reichweite seines BidCos-RF Netzes analog zu einem HM-LGW-O-TW-W-EU zu erweitern. Hierbei gilt allerdings zu beachten, das auf Grund von technischen Einschränkungen des LAN-Gateway-Protokolles damit keine Reichweitenverlängerung mit homematicIP Geräten möglich ist. Lediglich für traditionelle BidCos-RF (homematic) Geräte lässt sich somit deren Reichweite verlängern. Des Weitern gilt zu beachten, das diese Funktionalität NICHT mit einem RPI-RF-MOD Funkmodul funktioniert da hier die notwendige, spezielle Funkmodul-Firmware nicht existiert.

# Hinweise
* Diese Betriebsart **funktioniert nicht** mit dem "**RPI-RF-MOD**" Funkmodul
* Der LAN-Gateway-Betrieb gilt nur für BidCos-RF (traditionelles 'homematic'), **homematicIP** (HmIP) wird nicht unterstützt
* Ein LAN Gateway sollte grundsätzlich per Netzwerk-Kabel ans Heimnetz angebunden sein, beim Betrieb via WLAN kann es zu Verbindungsstörungen mit der Zentrale kommen
* Wie bei einem originalen LAN-Gateway (HM-LGW-O-TW-W-EU) wird keinerlei WebUI oder ähnliches beim Hochfahren im LAN-GW Modus in Betrieb genommen. 

# Einrichtung
1. SSH Zugang via WebUI freischalten (Systemsteuerung->Sicherheit->SSH)
2. Via SSH Zugang als Nutzer 'root' zur Konsole das folgende Kommando ausführen:

   ```touch /usr/local/HMLGW```

3. RaspberryMatic neustarten (ggf. `reboot` Befehl eingeben)

Danach sollte RaspberryMatic normal hochfahren, jedoch in der Ausgabezeile seiner Versionsnummer dann den String `LAN-GW Mode (<IP-Adresse>)` unter Angabe seiner IP-Adresse ausgeben. Diese IP-Adresse kann dann in der eigentlichen CCU bzw. im Haupt-RaspberryMatic bei der Einrichtung des LAN-Gateway angegeben werden.

# Rückkehr zu "Nicht-LAN-Gateway-Betrieb"
Möchte man RaspberryMatic nicht mehr im LAN-Gateway Modus betreiben muss man lediglich via SSH/SFTP die Datei `/usr/local/HMLGW` wieder löschen und RaspberryMatic neustarten. Danach sollte es dann im Normalen modus hochfahren und die WebUI dann wieder verfügbar sein.