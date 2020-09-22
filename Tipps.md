# HomeMatic AccessPoint (HAP) als HmIP-Gateway

Ab Firmware 3.53.30.x kann der HAP als Gateway für die Reichweitenverlängerung von HmIP-Geräten verwendet werden.

**Achtung!** Ein dauerhhaft angeschlossenes Funkmodul RPI-RF-MOD ist zwingende Voraussetzung dafür! Ein HM-MOD-RPI-PCB oder sonstige Funkmodule sind nicht kompatibel.

Folgendes Vorgehen dafür:

1. Den AP **zwei mal** resetten:
   1. HAP stromlos machen.
   2. Strom wieder rein und gleichzeitig den Knopf drücken (4 sek.) -> LED blinkt gelb.
   3. Knopf kurz loslassen und wieder drücken (4 sek.) -> LED sollte kurz grün leuchten.
   4. mindestens 10 Sekunden warten, bis die LED wieder dauerhaft blau leuchtet, dann Schritt i. - iii. wiederholen.
2. In der RaspberryMatic sollte unter "Accesspoints mit inkompatibler FW" nun der AP auftauchen -> Firmware Update durchführen.
3. Wenn das Update fertig ist kann man den AP nun wie ein normales HmIP-Gerät anlernen.

## Bei Problemen

Folgendes kann man bei Problemen versuchen / prüfen:

* Wenn man die Firewall der RaspberryMatic nutzt, muss der folgende Port freigegeben werden: 9293
* Evtl. hilft es bei Problemen, direkt nach Beginn von Schritt 2 dem HAP die Internetverbindung im Router zu sperren.
* Dem HAP möglichst eine feste IP zuweisen, z.B. über den Router.