Ich kann nicht empfehlen als Update einer CCU3 zur RaspberryMatic die Datei RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz zu benutzen.
Es gab schon mehrmals Probleme, daß auf einer CCU3 mit neuester Firmware ein Update der RaspberryMatic installiert wurde, bei der die Firmware älter war.
Das liegt daran, daß Jens Maus mit der neuesten Firmware nicht zeitgleich fertig werden kann.
Wenn man das Update wie oben beschrieben durchgeführt hat, läßt sich ein Backup **nicht** mehr einspielen, weil die Firmware der RaspberryMatic eine ältere ist. 
_**Wenn man die RaspberryMatic nur ausprobieren möchte, gibt es keinen Weg zurück zur CCU3!**_

Ich würde folgende Vorgehensweise vorschlagen:
1. Man zieht ein Backup der CCU3
2. Man flasht eine **neue, am besten eine high endurance oder max endurance micro SD-Karte** mit der neuesten Firmware 
   RaspberryMatic-X.XX.XX.YYYYMMDD.rpi3.zip
3. Man zerlegt die CCU3 und tauscht die Micro-SD-Karten und startet die frish geflashte RaspberryMatic, nachdem man diese wieder zusammengebaut hat.
4. Man spielt das Backup wieder ein, das man vorher von der CCU3 gezogen hat.
  
    _**Wenn man die RaspberryMatic nur ausprobieren möchte, kann man durch den Tausch der Micro-SD-Karten jederzeit zurück zur CCU3.**_