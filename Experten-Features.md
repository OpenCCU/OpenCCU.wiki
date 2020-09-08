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

Um RaspberryMatic mittels WLAN an sein Netzwerk anzubinden müssen folgende Schritte vorgenommen werden:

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

**Hinweis**: Ein paralleler Betrieb von LAN und WLAN Anschluss ist nicht möglich. D.h. man muss das Ethernet-Kabel abgezogen haben wenn RaspberryMatic hochfährt damit er das WLAN als präferiertes Netzwerk überhaupt initialisiert.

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