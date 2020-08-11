# Firmware-Update

Der wichtigste Punkt zuerst: Vor jedem Update ein Backup erstellen!
Dazu auf der WebUI anmelden und unter _Einstellungen -> Systemsteuerung -> Sicherheit -> Backup_ ein Backup erstellen. Nach kurzer Wartezeit wird das Backup zum Download angeboten, dieses gut verwahren.

Ein reguläres Firmware-Update findet analog zur CCU2/3 statt: Update herunterladen und über die WebUI hochladen und installieren.
* Über _Einstellungen -> Systemsteuerung -> Zentralen-Wartung -> Herunterladen_ kommt man auf die Download-Seite für die Updates. Dort die passende Update-Datei herunterladen.
  * Achtung! Darauf achten die richtige Version für die verwendete Plattform herunterzuladen!
* Unter _Einstellungen -> Systemsteuerung -> Zentralen-Wartung -> Heruntergeladene Software auswählen_ die Zip-Datei auswählen (nicht das ausgepackte Verzeichnis!) und dann darunter _Hochladen_ drücken.
* Es kann nun je nach Netzwerkanbindung und u.U. bis zu 30-60 Minuten dauern, bis das Update auf die RaspberryMatic übertragen wurde. Nicht den Browser schließen oder die Seite neu laden!
* Wenn das Hochladen fertig ist kann man durch Drücken von _Start Update_ das eigentliche Update anstoßen. Auch das kann ggf. nochmal etliche Minuten dauern. Hier kann man aber bei Bedarf nach einigen Minuten einen Refresh der momentan angezeigten Webseite durchführen und sollte dann zu einer Textausgabe kommen die den Status des Firmware-Updates anzeigt.
* Nach dem Update begrüßt einen irgendwann wieder der Login-Bildschirm der WebUI. Ein weiterer Indikator für ein wieder hochgefahrenes System ist bei Raspberry Pi oder Tinkerboard die grüne LED, die bei betriebsbereitem System im sogenannten "Heartbeat"-Modus regelmäßig blinkt. Bei NUC / OVA hilft ggf. ein Blick auf die Konsole.

Nach dem Update kann es zu Darstellungs- oder Funktionsfehlern in der WebUI kommen, daher nach jedem Update den Browser-Cache löschen.

## Was tun wenn's schief geht?
* Vorgehen wie bei einer [Neuinstallation](../Installation) (bei Raspberry Pi und Tinkerboard am Besten mit einer neuen SD-Karte, bei OVA ggf. eine neue VM erstellen), anschließend wenn RaspberryMatic hochgefahren ist, das vorher erstellte Backup über _Einstellungen -> Systemsteuerung -> Sicherheit -> Backup_ zurückspielen.