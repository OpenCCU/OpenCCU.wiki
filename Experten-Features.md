Zusätzlich zu den Standardfunktionen, die über die normale Weboberfläche (WebUI) konfiguriert werden können, stellt OpenCCU weitere **„Experten‑Features“** bereit. Dabei handelt es sich um zusätzliche Funktionalitäten, die in der Regel **über die Kommandozeile** aktiviert/deaktiviert werden und **bewusst nicht** als Schalter in der WebUI verfügbar sind – mitunter aus guten Gründen.

Bitte diese Funktionen mit **Umsicht** einsetzen; je nach Umgebung können sie sich **negativ** auf Stabilität und Verfügbarkeit auswirken.

## WLAN/WiFi Nutzung

Entgegen der Standardeinstellung, OpenCCU ausschließlich per Ethernet/LAN anzubinden, kann die Zentrale prinzipiell auch per **WLAN/Wi‑Fi** mit dem Heimnetz verbunden werden.

**Warnung:** Diese Betriebsart wird **nicht empfohlen**, da WLAN in der Regel nicht die Stabilität einer kabelgebundenen Verbindung erreicht und es zu Zugriffsproblemen oder Ausfällen bei externen Abfragen kommen kann. WLAN sollte nur genutzt werden, wenn **keine kabelgebundene Alternative** möglich ist.

OpenCCU unterstützt die folgende **getestete** WLAN‑Hardware:
* Onboard‑WLAN des **Raspberry Pi 4**, **Raspberry Pi 3** bzw. **Raspberry Pi Zero W**
* [Edimax EW‑7612UAN V2 – RTL81xx‑basierter USB‑WiFi‑Stick](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n300/ew-7612uan_v2/)
* [ThePiHut – RT2xx‑basierter USB‑WiFi‑Stick](https://thepihut.com/collections/raspberry-pi-wifi/products/usb-wifi-adapter-for-the-raspberry-pi)

Andere WLAN‑Adapter wurden **nicht** getestet und können Probleme verursachen.

**Hinweis:** Ein **paralleler Betrieb** von **LAN** und **WLAN** ist nicht möglich. Das **Ethernet‑Kabel** muss beim Hochfahren **abgezogen** sein, damit WLAN als präferiertes Netzwerk überhaupt initialisiert wird.

### WLAN/WiFi Verbindung einrichten

Soll OpenCCU statt über LAN ein vorhandenes WLAN/ Wi‑Fi nutzen, kann das verwendete Installations‑Medium (z. B. die **SD‑Karte**) an einen PC angeschlossen und auf der **FAT32‑Boot‑Partition** (`/boot`) eine Datei **`SetupWIFI`** (Groß‑/Kleinschreibung beachten, **keine** Dateiendung) mit **genau zwei Zeilen** angelegt werden:

```
SSID
WLAN-Passwort
```

Zeile 1 enthält die **SSID**, Zeile 2 den **Pre‑Shared Key** (WLAN‑Passwort). Beim nächsten Start (ohne Ethernet‑Kabel) erkennt OpenCCU die Datei automatisch und versucht, eine Verbindung zum angegebenen WLAN aufzubauen.

Alternativ ist dies auch auf einem **bereits laufenden** System möglich: Die Datei `SetupWIFI` unter **`/etc/config`** anlegen und anschließend **neu starten**. Wird die Datei dort gefunden, erzeugt OpenCCU automatisch eine passende **`/etc/config/wpa_supplicant.conf`** mit den WLAN‑Zugangsdaten.

## Bluetooth-Nutzung

TBD

## LAN-Gateway Betrieb

OpenCCU kann auch als reines **BidCos‑LAN‑Gateway** betrieben und an eine **CCU** oder eine andere **OpenCCU** angebunden werden, um die **Reichweite** für **BidCos‑RF (HomeMatic)**‑Geräte – analog zum `HM-LGW-O-TW-W-EU` – zu vergrößern. Aufgrund technischer Einschränkungen des LAN‑Gateway‑Protokolls ist **keine Reichweitenverlängerung** für **Homematic IP (HmIP)** möglich. Die LAN‑Gateway‑Funktion in OpenCCU unterstützt BidCos‑RF seit jeher; seit **3.67.10.20230114** funktioniert sie nicht nur mit `HM-MOD-RPI-PCB`, sondern auch mit `RPI-RF-MOD` und `HmIP-RFUSB`.

Wer die Reichweite von **HmIP** erhöhen möchte, muss dies über dafür vorgesehene Geräte/Wege tun (z. B. **„reichweitenverlängerte“** Aktoren wie `HmIP-PSM` oder über einen `HmIP-HAP`, der an OpenCCU angelernt wird).

### Hinweise
* Der LAN‑Gateway‑Betrieb gilt **nur** für **BidCos‑RF** (klassisches „HomeMatic“); **Homematic IP** wird **nicht** unterstützt.
* Ein LAN‑Gateway sollte **grundsätzlich per Kabel** angebunden sein; bei WLAN‑Betrieb drohen Verbindungsstörungen.
* Wie beim originalen LAN‑Gateway (`HM-LGW-O-TW-W-EU`) wird **keine WebUI** gestartet, wenn OpenCCU im LAN‑GW‑Modus läuft.

### Einrichtung
1. In der WebUI die **Firewall** für die *Homematic XML‑RPC API* freigeben (`Systemsteuerung → Firewall konfigurieren`).
2. **SSH‑Zugang** in der WebUI freischalten (`Systemsteuerung → Sicherheit → SSH`).
3. Per SSH als Benutzer `root` anmelden und folgendes Kommando ausführen:
   ```
   touch /usr/local/HMLGW
   ```
4. OpenCCU **neu starten** (z. B. mit `reboot`).

Nach dem Neustart fährt OpenCCU normal hoch, zeigt in der Versionszeile jedoch **`LAN-GW Mode (<IP-Adresse>)`** an. Diese IP‑Adresse kann anschließend in der „Haupt‑CCU/OpenCCU“ bei der **LAN‑Gateway‑Konfiguration** eingetragen werden.

### Rückkehr zu „Nicht‑LAN‑Gateway‑Betrieb“
Soll OpenCCU wieder im **Normalbetrieb** laufen, die Datei **`/usr/local/HMLGW`** löschen und neu starten. Alternativ lokal anmelden (z. B. Monitor+Tastatur, `ALT+F2`, Login `root`) und ausführen:
```
rm -f /usr/local/HMLGW && reboot
```

## USV Client/Server (NUT)

Wer eine **unterbrechungsfreie Stromversorgung (USV)** nutzt, kann OpenCCU ab **beta5** entweder als **NUT‑Client** mit einem NUT‑Server verbinden oder – sofern von **[NUT](http://networkupstools.org/)** unterstützt – eine USV **direkt per USB** am Raspberry Pi betreiben.

**Beispiel: OpenCCU als NUT‑Client** (z. B. USV am Synology NAS):

1. **SSH** in der WebUI freischalten (*Systemsteuerung → Sicherheit → SSH*).
2. Per SSH als `root` anmelden und **`/etc/config/nut/nut.conf`** anpassen:  
   `MODE=netclient` (Standard ist `none`).
3. In **`/etc/config/nut/upsmon.conf`** die **`MONITOR`‑Zeile aktivieren** (Kommentarzeichen `#` entfernen) und korrekt setzen, z. B.:
   ```
   MONITOR ups@bigserver 1 <USERNAME> <PASSWORD> slave
   ```
   Statt `ups@bigserver` z. B. `ups@<IP-ADRESSE>` verwenden. Für **Synology NAS** gilt: Benutzername `monuser`, Passwort `secret` (es ist **kein** Benutzer auf dem NAS anzulegen).
4. NUT‑Dienst neu starten:
   ```
   /etc/init.d/S51nut restart
   ```

Danach läuft der NUT‑Daemon **`upsmon`** und überwacht die USV. Bei Stromausfall wird zunächst eine **Alarmmeldung** im HomeMatic‑System erzeugt; bei längerem Ausfall fährt OpenCCU **geordnet** herunter.

**Hinweis:** Der Betrieb als **NUT‑Server** (direkter USB‑Anschluss) ist prinzipiell über die Konfiguration unter **`/etc/config/nut`** möglich, wurde aber noch nicht umfassend getestet. Siehe die **[NUT‑Dokumentation](http://networkupstools.org/documentation.html)** für die Anpassung der Konfiguration an eigene Bedürfnisse.

## USB-Boot

Mit **Raspberry Pi 3/4** ist es möglich, OpenCCU **vollständig von USB‑Medium** (USB‑Stick bzw. USB‑Festplatte/SSD) zu betreiben. Dazu die `*.img`‑Datei **statt** auf eine microSD‑Karte mit demselben Imaging‑Tool (z. B. Etcher – https://etcher.io) auf den **USB‑Datenträger** schreiben und diesen am Pi 3/4 **anschließen**.

**Bitte beachten:**  
USB‑Boot wird **nur** vom **Raspberry Pi 3** und **Raspberry Pi 4** unterstützt. Beim Pi 3, der **noch nie** per USB gebootet hat (z. B. fabrikneu), ist ein **einmaliger Start von microSD** nötig – dabei wird der USB‑Boot im EEPROM aktiviert. Anschließend die microSD entfernen und vom USB‑Medium booten. Beim Pi 3 ist aufgrund von **USB 2.0** mit **geringerer I/O‑Leistung** als bei microSD zu rechnen.

Beim **Raspberry Pi 4** muss eine **aktuelle EEPROM‑Firmware** vorhanden sein. Ggf. einmalig mit **Raspberry Pi OS** booten und das EEPROM aktualisieren (siehe **[Zusatzinfos](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711_bootloader_config.md#usbmassstorageboot)**). OpenCCU prüft beim Booten von USB, ob eine aktuelle EEPROM‑Version installiert ist. Zudem kann bei Start **ohne** SD‑Karte folgender Eintrag in **`/boot/config.txt`** nötig sein:
```
dtparam=sd_poll_once=on
```
Das vermeidet Warnungen wie `mmc0: timeout waiting for hardware interrupt`. Falls USB‑Boot mit Pi 4 **nicht** funktioniert, kann dies an **Adapter‑Spezifika** liegen (siehe *Finding the VID and PID of your USB SSD* im Raspberry‑Pi‑Forum). Die ermittelten „**quirks**“ können in **`/boot/cmdline.txt`** hinterlegt werden.

**Weitere Hinweise zum USB‑Boot:**
* Beste Performance: **Pi 4B** + **SSD** via **USB‑3 → SATA‑Adapter** (am USB‑3‑Port).
* **ASM1053/ASM1153**‑Adapter sind empfehlenswert.
* **JMSxxx**‑Adapter können problematisch sein; ggf. über `cmdline.txt`‑„quirks“ lauffähig.
* USB‑2/‑3‑Sticks funktionieren, bringen jedoch **keinen Vorteil** und sind **nicht empfohlen**.

**Einschränkungen / Limitierungen beim USB‑Boot:**  
Grundsätzlich sollte **nur das Boot‑USB‑Medium** angeschlossen sein. Ein weiteres USB‑Medium ist nicht nötig, da Benutzerdaten unter **`/usr`** auf dem Boot‑Medium abgelegt werden. Soll dennoch ein zweites Medium genutzt werden, beachten:
* **Pi 4B**: bootet korrekt vom vorgesehenen USB‑Medium (zweites Medium darf **nicht bootfähig** sein).
* **Pi 3B(+)**: bootet **nicht korrekt**, wenn das zweite USB‑Medium mit **FAT/FAT32/NTFS** formatiert ist; mit **F2FS** startet der Boot.

**Tweaks für USB‑Boot:**  
Systembedingt zeigt die rote Raspi‑LED nicht die Aktivität (R/W) des USB‑Boot‑Mediums an. Ein anderer LED‑Trigger kann gesetzt werden:
* Nur Boot‑Medium am USB:  
  ```
  echo usb-host >/sys/class/leds/led1/trigger
  ```
* Mehrere USB‑Geräte angeschlossen (USB‑Platine, USV etc.):  
  ```
  echo activity >/sys/class/leds/led1/trigger
  ```

Für das **automatische Setzen** des Triggers nach Neustart kann ein WebUI‑Programm mit **leerem WENN** angelegt werden; in **DANN** ein Einzeiler, z. B.:  
`system.Exec("echo usb-host >/sys/class/leds/led1/trigger");`

## Monit-WatchDog Weboberfläche

Neuere OpenCCU‑Versionen integrieren den Software‑Watchdog **Monit**, der abgestürzte oder nicht reagierende Prozesse automatisch **neu startet**, damit alle CCU‑Dienste zuverlässig laufen.

Standardmäßig arbeitet Monit **im Hintergrund**. Zusätzlich zum CLI‑Zugriff via SSH kann eine **Weboberfläche** aktiviert werden:

1. Per **SSH** auf der OpenCCU anmelden.
2. Datei **`/usr/local/etc/monit.cfg`** erstellen (z. B. mit `vi /usr/local/etc/monit.cfg`).
3. Beispiel‑Konfiguration **mit Nutzer/Passwort**:
   ```
   set httpd port 2812
       allow 192.168.x.x/24  # Eigenes Netz oder Host-IP(s)
       allow user:passwort   # Bei Sonderzeichen Passwort in "..." setzen
   ```
   Beispiel **mit htpasswd‑Datei**:
   ```
   set httpd port 2812
       allow 192.168.x.x/24  # Eigenes Netz oder Host-IP(s)
       allow md5 /pfad/zur/htpasswd-datei
   ```
4. Monit die Konfiguration neu einlesen lassen: `monit reload`
5. In der **Firewall** den Port **2812** für den Zugriff freigeben.

Danach ist Monit über folgende URL erreichbar:  
`http://<IP-der-CCU>:2812`

# HB-RF-ETH Anbindung

Mit dem [HB‑RF‑ETH von Alexander Reinert](https://github.com/alexreinert/PCB#hb-rf-eth) (siehe auch **[Einleitung → Voraussetzungen](Einleitung#vorraussetzungen)**) ist es ab **3.55.10.20210213** möglich, ein Funkmodul (`RPI-RF-MOD` oder `HM-MOD-RPI-PCB`) **abgesetzt über das Netzwerk** zu betreiben – z. B. für **virtualisierte OpenCCU** oder um das Funkmodul **entstört** (weg vom Pi/Tinkerboard) zu platzieren.

**Bitte beachten:**
* HB‑RF‑ETH ausschließlich über **verkabeltes Netzwerk** betreiben. **WLAN/VPN** kann aufgrund höherer Latenzen unzuverlässig sein.
* Es kann nie **mehr als ein** über HB‑RF‑ETH angebundenes Funkmodul genutzt werden. Werden zwei Module (GPIO + HB‑RF‑ETH) angeschlossen, wird eines für **HomeMatic (BidCos‑RF)** und das andere nur für **Homematic IP** genutzt – **keine** Reichweitenverlängerung. Für Reichweite ggf. **LAN‑Gateway** (BidCos‑RF) bzw. **HAP** (HmIP) verwenden.
* Während Start und Betrieb muss das HB‑RF‑ETH **stabil erreichbar** sein. Bei Verbindungsunterbrechung wird ein **Alarm** generiert; ggf. ist ein **Neustart** von OpenCCU erforderlich.

## Einbinden in OpenCCU

1. Dem HB‑RF‑ETH eine **feste IP‑Adresse** geben (Router‑Reservierung oder direkt in dessen Weboberfläche).
2. **Einstellungen → Systemsteuerung → Erweiterte Einstellungen**: **IP‑Adresse** des HB‑RF‑ETH eintragen.
3. OpenCCU **neu starten** (`reboot`) – oder, falls das Funkmodul erst noch umgebaut wird, die Zentrale **herunterfahren** (`poweroff`), Funkmodul umbauen, HB‑RF‑ETH in Betrieb nehmen und **danach** OpenCCU starten.

Alternativ kann die IP‑Adresse per SSH in **`/etc/config/hb_rf_eth`** eingetragen werden.

## Anbindung wieder entfernen

1. **Einstellungen → Systemsteuerung → Erweiterte Einstellungen**: IP‑Adresse des HB‑RF‑ETH **entfernen**.
2. OpenCCU **neu starten**.

# Individueller Diagramm/Backup-Speicherpfad

Mit der Datei **`/etc/config/CustomStoragePath`** kann das **Standard‑Speicherverzeichnis** für Diagramme und Backups (i. d. R. USB‑Stick am Raspberry Pi bzw. `/usr/local/sdcard` bei USB‑Boot und OVA‑Systemen) auf ein beliebiges **Nutzerverzeichnis** umgestellt werden – lokal oder auf ein **gemountetes Netzlaufwerk** (z. B. NAS).

Inhalt von **`/etc/config/CustomStoragePath`**: absoluter Pfad, z. B.
* `/mnt` (z. B. für ein gemountetes Netzwerklaufwerk)

Nach dem Anlegen/Ändern ist ein **Neustart** erforderlich.

**Hinweis:** Verzeichnisse, die erst beim Hochfahren eingebunden werden (z. B. NFS, CIFS/SMB), sollten über **[`rc.prelocal`](#anbinden-eines-externen-nas-nfscifs-netzwerk-laufwerkes)** gemountet werden, damit sie anschließend via `CustomStoragePath` verfügbar sind.

# Eigene Aktionen während des Bootvorgangs

Um beim Start der Zentrale zu definierten Zeitpunkten **eigene Shell‑Kommandos** auszuführen (z. B. Mount eines NAS), können sog. **rc‑Skripte** angelegt werden. Existiert ein Skript nicht, wird es **übersprungen**.

| #   | Skriptpfad                   | Modus          | Ausführzeitpunkt |
|:---:|:-----------------------------|:---------------|:------------------|
| (1) | `/usr/local/etc/rc.init`     | Normal, LAN‑GW | **vor** der grundlegenden Systeminitialisierung |
| (2) | `/usr/local/etc/rc.postinit` | Normal, LAN‑GW | **nach** der Systeminitialisierung |
| (3) | `/usr/local/etc/rc.prelocal` | Normal         | **vor** Start der zentralen HomeMatic‑Dienste |
| (4) | `/usr/local/etc/rc.local`    | Normal         | **nach** dem Start aller Add‑ons |
| (5) | `/usr/local/etc/rc.postlocal`| Normal, LAN‑GW | **nach** dem Setzen der LEDs, am Ende des Bootvorgangs |

**Bitte beachten:**
* `rc.prelocal` ist ab **3.59.6.20210911** verfügbar.
* `rc.postlocal` ist ab **Snapshot 3.71.12.20230927‑398374** verfügbar (offizielles Release wird nachgetragen).
* Beim Booten im **„abgesicherten Modus“** (WebUI/Recovery) werden **alle rc‑Skripte unterdrückt**, damit fehlerhafte Skripte das Hochfahren nicht verhindern.

Die Skripte müssen mit dem **Shebang** beginnen (`#!/bin/sh`) und der **`ash`/`dash`‑Syntax** folgen (keine **`bash`‑Spezifika**). Außerdem benötigen sie **Ausführrechte** (`chmod a+rx <DATEI>`). Skripte am besten zunächst **interaktiv per SSH** testen.

Nachfolgend kurze Beispiele für typische Anwendungsfälle:

### Anbinden eines externen NAS (NFS/CIFS) Netzwerk-Laufwerkes

Mounten einer CIFS‑Freigabe in **`/usr/local/etc/rc.prelocal`**:
```sh
#!/bin/sh
mount -t cifs -o noserverino,vers=3.11,username=USER,password=PASS //192.168.1.1/fritz.nas/test/RM_B /mnt
```

Mounten einer NFS‑Freigabe in **`/usr/local/etc/rc.prelocal`**:
```sh
#!/bin/sh
mount -t nfs -o nolock,hard,intr,relatime 192.168.1.1:/volume1/Backup/Freigabe /mnt
```

**Hinweis:** `rc.prelocal` wird **vor** dem Start der CCU‑Add‑ons und **vor** den zentralen Diensten mit **bereits verfügbarem Netzwerk** ausgeführt. Ausführrechte setzen, z. B.:  
`chmod u+rx /usr/local/etc/rc.prelocal`

### Anbinden einer lokalen Partition (z. B. zusätzliche USB‑SSD)

Mount einer vorbereiteten lokalen Partition (z. B. `/dev/sda4`) in **`/usr/local/etc/rc.postinit`**:
```sh
#!/bin/sh
mount /dev/sda4 /mnt
```

### Ausschalten der Onboard‑LEDs (Raspberry Pi, Tinker Board)

Seit **3.59.6.20211009** können die Onboard‑LEDs eines Raspberry Pi/Tinker Board direkt über  
**„Einstellungen → Systemsteuerung → Erweiterte Einstellungen“** deaktiviert bzw. reaktiviert werden.

# Eigene Aktionen während des Herunterfahrens

**Vorschau:**

Auch beim **Herunterfahren** können eigene Shell‑Kommandos ausgeführt werden. Fehlt das Skript, wird es übersprungen.

| #   | Skriptpfad                    | Modus                         | Ausführzeitpunkt |
|:---:|:------------------------------|:------------------------------|:------------------|
| (1) | `/usr/local/etc/rc.shutdown`  | Normal, LAN‑GW, Safe‑Mode     | **direkt zu Beginn** des Shutdowns, **nach** dem Setzen der LEDs |

**Bitte beachten:**  
* `rc.shutdown` ist voraussichtlich ab **3.71.12.2023xxxx** verfügbar.
