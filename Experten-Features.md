Zusätzlich zur Standardfunktionalitäten die über die normale Weboberfläche (WebUI) konfiguriert werden können können in RaspberryMatic auch noch gewisse "Experten Features" genutzt werden. Bei diesen handelt es sich um zusätzliche Funktionalitäten die nicht nur via Kommandozeile aktiviert/deaktiviert werden müssen, sondern die mitunter auch aus gutem Grund nicht standardmäßig über eine Konfigurationsmöglichkeit in der WebUI verfügen. 

Es ist daher bei den hier aufgelisteten Experten-Features etwas Vorsicht geboten, da diese mitunter auch negative Effekte auf die Stabilität/Verfügbarkeit haben können.

## WLAN/WiFi Nutzung

Entgegen der Standardeinstellung RaspberryMatic nur via Ethernet/LAN anzubinden kann man es prinzipiell auch via WLAN mit seinem Heimnetzwerk verbinden.

**Warnung**: Dieser Weg wird aber ausdrücklich nicht empfohlen, da WLAN nicht die Stabilität eines verkabelten Netzes erreicht und es zu Problemen beim Zugriff oder auch bei Abfragen von externen Ressourcen kommen kann. Daher sollte die Anbindung via WLAN nur erfolgen wenn es keine andere Möglichkeit gibt.

RaspberryMatic unterstützt die folgende getestete WLAN Hardware:
* Onboard WLAN des RaspberryPi4, RaspberryPi3 bzw. RaspberryPi Zero W
* [Edimax EW-7612UAN V2 – RTL81xx based USB WiFi stick](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n300/ew-7612uan_v2/)
* [ThePiHut - RT2xx based USB WiFi stick](https://thepihut.com/collections/raspberry-pi-wifi/products/usb-wifi-adapter-for-the-raspberry-pi)

Andere WLAN Hardware wurde nicht getestet und es könnte damit prinzipiell gewisse Probleme geben.

**Hinweis**: Ein paralleler Betrieb von LAN und WLAN Anschluss ist nicht möglich. D.h. man muss das Ethernet-Kabel abgezogen haben wenn RaspberryMatic hochfährt damit er das WLAN als präferiertes Netzwerk überhaupt initialisiert.

### WLAN nachträglich auf einer bestehenden Installation aktivieren

1. SSH Zugang via WebUI freischalten (_Systemsteuerung -> Sicherheit -> SSH_) bzw. auf einem RaspberryPi Zero W einen Monitor+Tastatur anschliessen und ALT+F2 drücken, dann dort als 'root' einloggen.
2. Folgendes Kommando ausführen um die WLAN Schnittstelle zur Nutzung bzw. zur Suche der zur Verfügung stehenden WLANs in der Umgebung freizuschalten:

   ````rfkill unblock wifi````
3. Danach via Konsole das folgende Kommando ausführen um zu überprüfen ob das WLAN interface prinzipiell die NetzwerkID (SSID) des WLANs in das man sich verbinden möchte sehen kann:

   ````iw wlan0 scan````

   Das Kommando sollte daraufhin alle SSIDs ausgeben das das WLAN interface sieht oder eben eine Fehlermeldung bzw. keine Meldung wenn es keinerlei WLAN-Netzwerke sehen kann.
4. Wenn die eigene SSID gefunden wird kann folgendes Kommando ausgeführt werden um die Standardkonfigurationsdatei zu installieren:

    ````cp /etc/config_templates/wpa_supplicant.conf /etc/config/````

5. Dann folgenden Befehl ausführen:

   ````wpa_passphrase 'SSID' 'PASSWORT' >>/etc/config/wpa_supplicant.conf````

   Hierbei dann statt SSID den Namen des WLAN angeben und unter PASSWORT eben das Zugangspasswort des WLAN (_einfache_ Anführungszeichen verwenden!). Dieses Kommando hängt dann an die Datei `/etc/config/wpa_supplicant.conf` einen `network={}`-Abschnitt an, der der eingegebenen WLAN Konfiguration entspricht und in etwa wie folgt aussehen sollte:

   ````
   network={
        ssid="MeinWLAN"
        #psk="MeinP@$$w0rt"
        psk=b2d598e41aab96cbf9bfbeba890d45a15d05b9fe05c893d98b5dc53a100fedf9
   }
   ````

6. Nun die `/etc/config/wpa_supplicant.conf` Datei in einem Editor (z.B. 'vi') öffnen (oder z.B. per SCP runterladen und extern bearbeiten) und dort kontrollieren dass nur ein aktiver `network={}`-Abschnitt dort zu finden ist und ggf. den anderen Bereich mit "#"-Zeichen am Anfang auskommentieren.
7. Nun die Konfigdatei speichern bzw. in das `/etc/config/` Verzeichnis in RaspberryMatic zurückspielen.
8. RaspberryMatic neustarten (ggf. `reboot` Befehl eingeben) und das LAN-Kabel dann unmittelbar abziehen und nicht wieder verbinden.

Nach diesen Schritten sollte RaspberryMatic dann neustarten und sich beim Hochfahren mit dem WLAN verbinden (ggf. mit ALT+F2 auf die Konsole wechseln und den Verbindungsversuch beobachten).

### WLAN auf einer frischen Installation beim ersten Start automatisch einrichten

Wenn man bei einer frischen Installation möchte, dass sich der Raspberry gleich beim allerersten Boot mit dem WLAN verbindet, muss eine Datei namens `SetupWIFI` (Groß-/Kleinschreibung beachten, keine Dateiendung!) mit folgendem Inhalt unter `/boot` angelegt werden (das ist die Partition die man auch z.B. in Windows nach dem Flashen der SD-Karte sieht):

```
meineSSID
meinWLAN-Schlüssel
```

D.h. es gibt nur 2 Zeilen in der Datei, in der ersten steht der Name (SSID) des WLANs, in der zweiten Zeile der passende PreShared Key.

RaspberryMatic legt dann automatisch beim ersten Hochfahren eine passende `wpa_supplicant.conf` an.

## Bluetooth-Nutzung

TBD

## LAN-Gateway Betrieb

RaspberryMatic kann man prinzipiell auch als reiner _BidCos LAN-Gateway_ betrieben und somit an eine CCU oder anderes RaspberryMatic angebunden werden um so die Reichweite seines BidCos-RF Netzes analog zu einem HM-LGW-O-TW-W-EU zu erweitern. Hierbei gilt allerdings zu beachten, das auf Grund von technischen Einschränkungen des LAN-Gateway-Protokolles damit keine Reichweitenverlängerung mit homematicIP Geräten möglich ist. Lediglich für traditionelle BidCos-RF (homematic) Geräte lässt sich somit deren Reichweite verlängern. Des Weitern gilt zu beachten, das diese Funktionalität NICHT mit einem RPI-RF-MOD Funkmodul funktioniert da hier die notwendige, spezielle Funkmodul-Firmware nicht existiert.

### Hinweise
* Diese Betriebsart **funktioniert nicht** mit dem "**RPI-RF-MOD**" Funkmodul
* Der LAN-Gateway-Betrieb gilt nur für BidCos-RF (traditionelles 'homematic'), **homematicIP** (HmIP) wird nicht unterstützt
* Ein LAN Gateway sollte grundsätzlich per Netzwerk-Kabel ans Heimnetz angebunden sein, beim Betrieb via WLAN kann es zu Verbindungsstörungen mit der Zentrale kommen
* Wie bei einem originalen LAN-Gateway (HM-LGW-O-TW-W-EU) wird keinerlei WebUI oder ähnliches beim Hochfahren im LAN-GW Modus in Betrieb genommen. 

### Einrichtung
1. SSH Zugang via WebUI freischalten (Systemsteuerung->Sicherheit->SSH)
2. Via SSH Zugang als Nutzer 'root' zur Konsole das folgende Kommando ausführen:

   ```touch /usr/local/HMLGW```

3. RaspberryMatic neustarten (ggf. `reboot` Befehl eingeben)

Danach sollte RaspberryMatic normal hochfahren, jedoch in der Ausgabezeile seiner Versionsnummer dann den String `LAN-GW Mode (<IP-Adresse>)` unter Angabe seiner IP-Adresse ausgeben. Diese IP-Adresse kann dann in der eigentlichen CCU bzw. im Haupt-RaspberryMatic bei der Einrichtung des LAN-Gateway angegeben werden.

### Rückkehr zu "Nicht-LAN-Gateway-Betrieb"
Möchte man RaspberryMatic nicht mehr im LAN-Gateway Modus betreiben muss man lediglich via SSH/SFTP die Datei `/usr/local/HMLGW` wieder löschen und RaspberryMatic neustarten. Danach sollte es dann im Normalen modus hochfahren und die WebUI dann wieder verfügbar sein.

## USV Client/Server (NUT)
Nennt man eine unterbrechungsfreie Stromversorgung (USV) sein Eigen kann man seit der beta5 Version von RaspberryMatic dieses entweder als sogenannten Network UPS Tools (NUT) Client mit einem NUT Server verbinden oder aber eine von NUT (http://networkupstools.org/) unterstützte USV direkt via USB an den RaspberryPi anschliessen.
Um RaspberryMatic z.B. als NUT Client in Betrieb zu nehmen (wenn man z.B. seine USV an ein Synology NAS angeschlossen hat) kann man wie folgt vorgehen:

1. SSH Zugang via WebUI freischalten (_Systemsteuerung->Sicherheit->SSH_)
2. Via SSH Zugang als `root` zur Konsole die Datei `/etc/config/nut/nut.conf` anpassen und dort sicherstellen das der folgende Eintrag vorgenommen wurde (standardmäßig steht da `none`):

   ```MODE=netclient```

3. In der Datei `/etc/config/nut/upsmon.conf` sicherstellen das die `MONITOR` Zeile (ganz oben) aaskommentiert ist (entfernen des `#`) und der korrekte Eintrag zum NUT Server wie folgt steht:

   ```MONITOR ups@bigserver 1 <USERNAME> <PASSWORD> slave```

   Hierbei sollte statt `ups@bigserver` so etwas wie "ups@IP-ADRESSE" stehen und statt `<USERNAME>` und `<PASSWORD>` eben Nutzername+Passwort (für ein Synology NAS muss immer Nutzername: `monuser` und Passwort: `secret` verwendet werden, d.h. es muss kein NAS nutzer oder ähnliches angelegt werden).
4. Den NUT Dienst mittels folgendem Kommando neustarten:

   ```/etc/init.d/S51nut restart```

Danach sollte der NUT Daemon `upsmon` laufen und die USV entsprechend überwachen und dann bei Ausfall der Stromes als erstes eine Alarmmeldung innerhalb des HomeMatic-Systems generieren und dann bei zu langem Ausfall auch RaspberryMatic automatisch geordnet herunterfahren.

**HINWEIS**: Der Betrieb auch als NUT Server (d.h. direkter Anschluss einer USV via USB) sollte prinzipiell über die Konfigurationsdateien unter `/etc/config/nut` möglich sein, da dies aber noch nicht ausreichend getestet wurde soll hier lediglich auf die [Dokumentation zu NUT](http://networkupstools.org/documentation.html) verwiesen werden da dies analog dazu möglich sein sollte die NUT Konfiguration somit auf seine eigenen Bedürfnisse anzupassen.

## USB-Boot
Bei RaspberryMatic ist es mitunter möglich bei Einsatz eines RaspberryPi3 oder RaspberryPi4 das gesamte System von einem USB-Medium (Memory Stick bzw. USB Festplatte/SSD) zu betreiben. Hierzu ist es notwendig die `*.img` Datei statt auf einer microSD Karte auf einem USB Memory Stick oder USB Festplatte/SSD mit dem selben Imaging Tool (Etcher – https://etcher.io) auf den USB Datenträger zu kopieren und dann diesen an den RaspberryPi3/Pi4 anzuschliessen.

_Bitte beachten:_
Die Möglichkeit von USB zu booten kann technisch bedingt momentan NUR ein RaspberryPi3 bzw. RaspberryPi4 leisten. Andere Modelle bieten diese Möglichkeit momentan nicht. Wenn ein RaspberryPi3 eingesetzt wird und dieser vorher noch NIE via USB gebootet wurde (z.B. fabrikneu) ist es trotzdem notwendig die neueste Version von RaspberryMatic ein einzelnes mal von microSD booten zu lassen. Bei diesem initialen Boot der neuen Version wird dann der RaspberryPi3 so umprogrammiert das die USB Boot Funktion aktiviert wird. Danach kann dann die microSD Karte gegen den USB Stick/Festplatte/SSD getauscht werden (sicherstellen das microSD Karte entfernt wurde!) und der RaspberryPi3 sollte dann von dem USB Medium booten und auch darauf arbeiten.
Bei Betrieb des RaspberryPi3 via eines USB Mediums gilt zu beachten, dass der RaspberryPi3 lediglich über USB2.0 verfügt und dadurch die Schreib-/Lesegeschwindigkeit nicht dem entspricht welche bei Betrieb via microSD Karte geleistet werden kann. Es muss daher mit einer verminderten Schreib-/Lesegeschwindigkeit gerechnet werden.

Bei Einsatz eines RaspberryPi4 zum USB-Boot muss beachtet werden, dass dieser über eine notwendigerweise aktuelle EEPROM Firmware verfügt. Dazu kann es notwendig sein diesen RaspberryPi4 einmalig via RaspberryPiOS zu booten damit dieses EEPROM aktualisiert wird (siehe [Zusatzinfos](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711_bootloader_config.md#usbmassstorageboot)). Zusätzlich wird dann beim Booten von RaspberryMatic via USB sichergestellt das die jeweils aktuellste EEPROM Version installiert ist. Des Weiteren kann es notwendig sein, beim Booten ohne installierte SD Karte die Option `sd_poll_once=on` bei `dtparam` in der `/boot/config.txt` Datei zu vermerken. Dies sollte dann ausgegebene Warnungen wie `mmc0: timeout waiting for hardware interrupt` vermeiden. Sollte das Booten via USB mit einem RaspberryPi4 mit der aktuellen RaspberryMatic Version nicht funktionieren, kann das mitunter and fehlenden Anpassungen für die genutzte SSD liegen (siehe hierzu[Finding the VID and PID of your USB SSD](https://www.raspberrypi.org/forums/viewtopic.php?t=245931)). Wenn dann die passende Adapter-ID dann gefunden ist können diese "quirks" Parameter in der `/boot/cmdline.txt` hinterlegt werden.

_Weitere Hinweise zum USB-Boot:_
* die beste Performance bekommt man mit einem Pi4B und einer mittels USB3 --> SATA Adapter angeschlossenen SSD (am USB3 Port angeschlossen)
* USB3 --> SATA Adapter mit ASM1053 / ASM1153 Chipsatz sind zu empfehlen
* USB3 --> SATA Adapter mit JMSxxx Chipsatz sind problematisch, können aber mittels Anpassungen in der `/boot/cmdline.txt` (siehe oben) funktionieren
* USB2/3 Sticks funktionieren, bringen aber keinen Vorteil und sind nicht zu empfehlen

_Einschränkungen / Limitierungen beim USB-Boot:_

Grundsätzlich sollte nur das USB-Bootmedium angesteckt sein. Ein weiteres USB-Medium ist nicht notwendig da alle Benutzerdaten im /usr - Bereich auf dem Bootmedium gespeichert werden. Möchte man doch ein zweites USB-Medium nutzen sollte man folgendes beachten.
* der Pi4B bootet immer korrekt vom richtigen USB-Medium (das 2. USB-Medium darf natürlich nicht bootfähig sein)
* der Pi3B(+) bootet nicht korrekt wenn das 2. USB-Medium mit FAT / FAT32 / NTFS formatiert ist. Mit FSFS Formatierung wird gebootet.

_Tweaks für USB-Boot:_

Systembedingt kann die rote Raspi-LED nicht die Aktivität (lesen/schreiben) des USB-Bootmediums (wie bei der SD-Karte) anzeigen.
Man kann aber einen anderen "Trigger" für die LED wählen.
* ist einzig das Bootmedium an USB angeschlossen bietet sich `usb-host` an. Per ssh setzen mit `echo usb-host >/sys/class/leds/led1/trigger` 
* sind mehrere USB-Geräte angeschlossen (USB-Platine, USV etc.) bietet sich `activity` an. Per ssh setzen mit `echo activity >/sys/class/leds/led1/trigger`

Zum automatischen setzen des Triggers nach Reboot kann man ein WebUI-Programm mit leerem WENN anlegen. In das DANN kommt ein Einzeilerscript:
z.B. `system.Exec("echo usb-host >/sys/class/leds/led1/trigger");`

## Monit-WatchDog Weboberfläche

In neueren RaspberryMatic Versionen ist ja ein sogenannter Software-WatchDog names "Monit" integriert der automatisch abgestürzte oder nicht mehr reagierende Prozesse neustartet um sicherzustellen das alle essentiellen CCU Dienste jederzeit problemlos funktionieren.

Normalerweise läuft dieser WatchDog völlig autark im Hintergrund und übernimmt dort die Überwachung. Zusätzlich zum Kommandozeileninterface via SSH existiert jedoch auch die Möglichkeit eine Weboberfläche hierfür anzeigen zu lassen. Um diese Oberfläche in Raspberrymatic zu aktivieren und dessen Webseite freizugeben kann man wie folgt vorgehen:

1. Als erstes müsst ihr euch auf der Raspberrymatic per SSH einloggen.
2. Dort erstellt man die Datei `monit.cfg` im Verzeichnis `/usr/local/etc/`.

   Am einfachsten ruft man hierfür den Editor `vi` über `vi /usr/local/etc/monit.cfg` auf.
3. In diese Datei schreibt ihr folgenden Inhalt wenn ihr "Nutzername" und "Passwort" zum zugriff nutzen wollt:
   ```
   set httpd port 2812
       allow 192.168.x.x/24 # Dein Netz oder eine/mehrere Host IP's
       allow user:passwort # Wenn das Passwort Sonderzeichen enthält, muss es in "" gesetzt werden.
   ```
   oder man schreibt folgenden Inhalt für die nutzung einer verschlüsselten `htpasswd` datei:
   ```
   set httpd port 2812
       allow 192.168.x.x/24 # Dein Netz oder eine/mehrere Host IP's
       allow md5 /pfad/zur/htpasswd-datei
   ```
4. Nach speichern und beenden von vi kehrt man zur Kommandozeile zurück.
5. Dort lasst ihr den Monit dienst die Konfigurationsdaten neu einlesen via: `monit reload`

Solltet man einen Schreibfehler in der monit.cfg Datei haben, so wird euch die Kommandozeile drauf hinweisen. Mann könnt dann über `vi /usr/local/etc/monit.cfg` wieder die Datei öffnen und den Fehler beheben. Jetzt muss man noch in der Firewall den Port 2812 für den Zugriff auf die Monit Prozess-Überwachung freigeben.

Danach sollte dann er Zugriff auf die Monit Weboberfläche über folgende URL möglich sein:

`http://ip-der-ccu:2812`
