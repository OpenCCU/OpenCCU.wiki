## Firmware Update/Upgrade

### Firmware-Update über die WebUI

**Wichtig:** Vor **jedem** Update/Upgrade ein [Backup erstellen](#backup--restore) und sicher aufbewahren.

Ein reguläres Firmware-Update/Upgrade erfolgt über **Einstellungen → Systemsteuerung → Zentralen-Wartung**. Dort werden die aktuell installierte sowie die neueste verfügbare Software-Version und der für das Update verfügbare Speicherplatz angezeigt. Ist nicht genügend Speicherplatz vorhanden, wird der Upload gesperrt.

**Automatisches Update (empfohlen):**

1. In der WebUI anmelden und unter **Einstellungen → Systemsteuerung → Sicherheit → Backup erstellen** ein Backup der aktuellen Konfiguration erzeugen. Die heruntergeladene `*.sbk`-Datei sicher verwahren.
2. Unter **Einstellungen → Systemsteuerung → Zentralen-Wartung** auf **Automatisches Update durchführen** klicken. OpenCCU lädt daraufhin die zur eingesetzten Plattform passende Update-Datei direkt herunter.
3. Anschließend das Update mit **Update starten** auslösen. Der Vorgang kann mehrere Minuten dauern und ggf. **mehrere Neustarts** erfordern. Bei Bedarf nach einigen Minuten die WebUI aktualisieren; es erscheint eine Statusseite zum Firmware-Update oder eine Aufforderung, bis zum Neustart zu warten.

**Manuelles Update:**

1. Wie oben ein Backup der aktuellen Konfiguration erzeugen und sicher verwahren.
2. Unter **Einstellungen → Systemsteuerung → Zentralen-Wartung → Herunterladen** zur **[Download-Seite](https://github.com/OpenCCU/OpenCCU/releases/latest)** wechseln und die **passende** Update-Datei für die eingesetzte Plattform herunterladen (z. B. `*-rpi3.zip` für CCU3/ELV-Charly/Raspberry Pi 3 oder `*-ova.zip` für virtuelle Maschinen).
   **Achtung:** Unbedingt die korrekte Datei für die Zielplattform auswählen.
3. Unter **Heruntergeladene Software auswählen** die **ZIP-Datei** auswählen und anschließend **Hochladen**.
   **Achtung:** Wirklich die **`*.zip`** hochladen – **kein** entpacktes Archiv. Browser/Tab während des Uploads **nicht** schließen oder neu laden.
4. Nach Abschluss des Uploads das Update mit **Update starten** auslösen (Ablauf wie oben).

Nach erfolgreichem Update erscheint wieder der WebUI-Login. Ein zusätzlicher Indikator für ein gestartetes System ist bei Einplatinencomputern (z. B. Raspberry Pi) die **grüne Board-LED**, die im **Heartbeat-Modus** pulsiert (siehe [Status-LED-Funktion](#status-led-funktion)). Bei virtuellen Maschinen hilft ggf. ein Blick auf die Konsole. Treten nach dem Update Darstellungs-/Funktionsprobleme in der WebUI auf, bitte den **Browser-Cache leeren**.

### Firmware-Update über die Kommandozeile (SSH)

Alternativ kann ein Update auch per SSH (siehe [Manuelles Backup über die Kommandozeile](#manuelles-backup-über-die-kommandozeile-ssh)) mit dem Skript `checkFirmwareUpdate.sh` durchgeführt werden:

```
/bin/checkFirmwareUpdate.sh -b -a -r
```

Dabei erstellt `-b` vor dem Update ein Backup im Standard-Backuppfad, `-a` lädt die neueste Version herunter und spielt sie ein und `-r` startet das System anschließend direkt neu. Ohne Optionen wird lediglich geprüft, ob eine neue Version verfügbar ist.

### Firmware-Update bei Container-Varianten

Bei den Container-Varianten erfolgt das Update nicht über die WebUI, sondern über die jeweilige Plattform. Die Konfiguration bleibt dabei erhalten:

* **Docker/OCI:** Das Skript `install-docker.sh` erneut ausführen bzw. das Image per `docker pull`/Docker Compose aktualisieren, siehe [Docker Container (OCI)](Installation-Docker-OCI).
* **LXC:** Das Skript `install-lxc.sh` mit dem Parameter `update` ausführen, siehe [Linux Container (LXC)](Installation-LXC#update).
* **Kubernetes:** Den Helm-Chart per `helm upgrade` aktualisieren, siehe [Kubernetes/K8s](Installation-Kubernetes).
* **Home Assistant:** Die OpenCCU App wie jede andere Home Assistant App über die Home-Assistant-Oberfläche aktualisieren. Ein Zurückkehren zu einer älteren Version ist nur über ein vorher erstelltes Home-Assistant-Backup der App möglich.

### Vorgehen bei fehlgeschlagenem Update/Upgrade

Schlägt ein Update/Upgrade **wider Erwarten** fehl, kann es über das **Recovery-System** durchgeführt werden. Dazu unter **Einstellungen → Systemsteuerung → Zentralen-Wartung → Neustart im Recovery Modus** den Neustart auslösen. Anschließend ist die Recovery-WebUI erreichbar, über die administrative Aktionen – inkl. Firmware-Update – möglich sind.

Startet das System nach einem Update zwar, treten aber Probleme auf, die durch installierte CCU-Add-ons verursacht werden könnten, kann über **Einstellungen → Systemsteuerung → Zentralen-Wartung → Neustart im abgesicherten Modus** ein Neustart durchgeführt werden, bei dem OpenCCU ohne aktive CCU-Add-ons (bzw. ohne deren Startskripte) hochfährt.

Funktioniert auch dieser Weg nicht, bleibt jederzeit die **Neuinstallation** (z. B. bei Einplatinencomputern mit neuer SD-Karte, bei virtuellen Maschinen mithilfe einer neuen VM) gemäß **[Installation](Installation)**. Danach kann das zuvor gesicherte Backup über **Einstellungen → Systemsteuerung → Sicherheit** wiederhergestellt werden.

## Backup & Restore

Ein Backup enthält alle Nutzungs-/Konfigurationsdaten der OpenCCU (Programme, Einstellungen usw.) **inklusive** installierter CCU-Add-ons. Durch Einspielen eines Backups lässt sich rasch ein funktionsfähiger Zustand wiederherstellen.

**Hinweis:** Backups **regelmäßig** erstellen – mindestens **vor und nach größeren Änderungen** sowie **vor jedem Update**.

### Backup

#### Manuelles Backup über die WebUI

1. In der WebUI anmelden.
2. Zu **Einstellungen → Systemsteuerung → Sicherheit** navigieren.
3. **Backup erstellen** auswählen.
   Je nach Größe und Hardware benötigt die Erstellung einige Sekunden bis mehrere Minuten. Währenddessen die WebUI bzw. den Tab **nicht verlassen**.
4. Nach Abschluss bietet der Browser die Datei zum Download an – anschließend **sicher archivieren**.

#### Manuelles Backup über die Kommandozeile (SSH)

Voraussetzung: Ein **USB-Datenträger** (unterstütztes Dateisystem) ist eingesteckt **oder** ein externer Speicher (z. B. NAS via NFS/CIFS) ist gemountet.

1. SSH in der WebUI unter **Einstellungen → Systemsteuerung → Sicherheit** aktivieren (standardmäßig deaktiviert) und ein Passwort setzen.
2. Als Benutzer `root` per SSH oder lokal an der Konsole anmelden.
3. Backup mit folgendem Befehl in ein Zielverzeichnis erstellen:
   ```
   /bin/createBackup.sh <BACKUPDIR>
   ```
   `<BACKUPDIR>` z. B. durch `/media/usb0` (angeschlossener USB-Datenträger) ersetzen. Die Backup-Datei wird dort nach dem Muster `<Hostname>-<Version>-JJJJ-MM-TT-HHMM.sbk` abgelegt.

### Automatisches Backup (CronBackup)

OpenCCU erzeugt **jede Nacht um 00:07 Uhr** automatisch ein Konfigurationsbackup (`*.sbk`) und legt es in einem Backupverzeichnis ab. Standardmäßig ist dies:

* `/media/usb0/backup` – auf einem angeschlossenen USB-Datenträger (siehe unten),
* `/backup/openccu` – beim Betrieb als Home Assistant App (siehe unten).

Im Backupverzeichnis werden standardmäßig maximal **30** Backups aufbewahrt; ältere Backups werden automatisch gelöscht. Unter **Einstellungen → Systemsteuerung → Erweiterte Einstellungen** kann das automatische Backup über **Automatische Backups** deaktiviert, über **Backup-Speicherpfad** ein alternatives Backupverzeichnis und über **Backup-Anzahl (max.)** die maximale Anzahl aufzubewahrender Backups festgelegt werden. Bei dem Backupverzeichnis kann es sich auch um ein z. B. via NFS oder CIFS eingebundenes Netzwerklaufwerk eines NAS-Systems handeln (siehe [Eigene Aktionen während des Bootvorgangs](Experten-Features#eigene-aktionen-während-des-bootvorgangs)).

#### Auf angeschlossenem USB-Stick

Ist dauerhaft ein USB-Datenträger mit unterstütztem Dateisystem (FAT32, exFAT, NTFS, ext2/3/4, F2FS, HFS+) an das System angeschlossen, auf dem OpenCCU läuft, so erstellt OpenCCU automatisch jede Nacht ein Backup und legt es dort im Verzeichnis `backup` ab.

#### Home-Assistant Add-on (/backup/openccu)

Betreibt man OpenCCU als Home Assistant App, so werden die automatischen Konfigurationsbackups innerhalb von Home Assistant unter dessen vorkonfiguriertem Backuppfad (intern: `/backup/openccu`) abgelegt.

> [!NOTE]
> Läuft OpenCCU auf einem separaten System (z. B. Raspberry Pi oder CCU3) und ist lediglich über die Integration mit Home Assistant verbunden, enthalten die Backups von Home Assistant **kein** OpenCCU-Konfigurationsbackup. In diesem Fall die Backups wie oben beschrieben direkt in OpenCCU einrichten.

Wenn man auf diese innerhalb von Home Assistant erstellten OpenCCU-Konfigurationsbackups zugreifen möchte, muss man wie folgt vorgehen:

1. **Advanced SSH & Web Terminal App** installieren
   Damit man die Konfigurationsbackups via SCP oder SFTP von seiner Home-Assistant-Zentrale herunterladen kann, muss man als Erstes die App `Advanced SSH & Web Terminal` aus dem Home Assistant Community Store installieren:
   ![](images/ha/ha-addon-backup-step0.png)

2. **SCP/SFTP aktivieren**
   Um im späteren Verlauf die Konfigurationsbackupdateien (`*.sbk`) von Home Assistant via SCP oder SFTP herunterladen zu können, muss man in der App noch den Nutzernamen auf `root` ändern, ein Passwort vergeben sowie die Option `sftp` einschalten:
   ![](images/ha/ha-addon-backup-step1.png)

3. **sbk-Backup mit SCP/SFTP-Client herunterladen**
   Nachdem der SCP/SFTP-Zugang freigeschaltet ist, kann man sich mit einem geeigneten SCP/SFTP-Client mit dem Home-Assistant-Host verbinden und z. B. via `scp`-Kommando die `*.sbk`-Datei von einem anderen System herunterladen:
   ![](images/ha/ha-addon-backup-step2.png)

## Restore / Wiederherstellung

### Restore über die WebUI

1. In der WebUI anmelden.
2. Zu **Einstellungen → Systemsteuerung → Sicherheit** navigieren.
3. Im Bereich **Backup-Verwaltung** die gewünschte Backup-Datei auswählen.
4. Mit **Backup einspielen** den Vorgang starten; die Übertragung kann einen Moment dauern.
   **Zu beachten:** Wurde ein eigener **Sicherheitsschlüssel** vergeben, muss dieser eingegeben werden.
5. **System-Backup einspielen** löst den Neustart aus und übernimmt das Backup.

### Restore über die Kommandozeile (SSH)

Die Backup-Datei muss zuvor per **SCP** auf die OpenCCU kopiert oder auf einem **angeschlossenen/eingebundenen Datenträger** (z. B. USB-Stick, NFS-Share) vorhanden sein.

1. Per SSH als Nutzer `root` anmelden.
2. Restore starten:
   ```
   /bin/restoreBackup.sh [-c] [-b] [-r] [-f] <PFAD_ZUM_BACKUP>
   ```
   Optionen:
   * `-c` – nur die Gültigkeit der Backup-Datei prüfen, ohne sie einzuspielen
   * `-b` – vor dem Einspielen ein Backup des aktuellen Zustands im Standard-Backuppfad erstellen
   * `-r` – nach dem Einspielen sofort neu starten
   * `-f` – Einspielen erzwingen (Prüfung des Sicherheitsschlüssels übergehen)

   Beispiel:
   `/bin/restoreBackup.sh -r /media/usb0/backup/openccu-3.89.11.20260919-2026-10-04-0007.sbk`
3. Ohne Option `-r` anschließend mit `reboot` neu starten.

Anschließend startet OpenCCU neu und spielt das ausgewählte Backup ein.

## Sicherheitshinweise

OpenCCU bringt bereits ab Werk eine Reihe von [Sicherheitsfunktionen](Einleitung#verbesserte-sicherheitsfunktionen) mit. Für einen sicheren Betrieb sollten zusätzlich folgende Hinweise beachtet werden:

* **Passwort setzen:** Unter **Einstellungen → Benutzerverwaltung** für den Benutzer `Admin` (und ggf. weitere Benutzer) ein sicheres Passwort vergeben. Ohne Passwort ist die WebUI für jeden im lokalen Netzwerk ohne Anmeldung zugänglich.
* **Kein Zugriff aus dem Internet:** Die WebUI und alle CCU-Dienste sind standardmäßig nur aus lokalen/privaten Netzen erreichbar. Diese Einschränkung kann unter **Einstellungen → Systemsteuerung → Erweiterte Einstellungen → Schutz vor externen Internetzugriffen** zwar deaktiviert werden, dies wird jedoch **ausdrücklich nicht empfohlen**.
* **Keine Port-Weiterleitung:** OpenCCU niemals über eine Port-Weiterleitung im Router aus dem Internet erreichbar machen. OpenCCU prüft regelmäßig, ob eine solche Port-Weiterleitung besteht, und meldet dies mit der WebUI-Alarmmeldung `WatchDog: security-portforward`. In diesem Fall die Port-Weiterleitung im Router entfernen. Die Prüfung kann unter **Erweiterte Einstellungen → Sicherheitsüberprüfung (Port-Forwarding)** deaktiviert werden.
* **Fernzugriff per VPN:** Für einen Zugriff von unterwegs stattdessen ein VPN nutzen, z. B. das in OpenCCU integrierte Tailscale-VPN oder ein VPN des eigenen Routers.
* **Firewall:** Unter **Einstellungen → Systemsteuerung → Firewall konfigurieren** lässt sich für die Programmierschnittstellen (**Homematic XML-RPC API**, **Remote Homematic-Script API**) sowie weitere Dienste festlegen, ob **Vollzugriff**, ein auf bestimmte IP-Adressen **eingeschränkter** Zugriff oder **kein Zugriff** erlaubt ist. Nicht benötigte Schnittstellen sollten möglichst eingeschränkt werden.
* **SSH nur bei Bedarf:** Der SSH-Zugang ist standardmäßig deaktiviert. Er sollte nur bei Bedarf unter **Einstellungen → Systemsteuerung → Sicherheit** aktiviert und mit einem sicheren Passwort versehen werden.
* **Verschlüsselte Verbindung:** Für den Zugriff auf die WebUI möglichst HTTPS verwenden. Wie sich ein eigenes Zertifikat einbinden lässt, beschreibt die [WebUI-Benutzung](WebUI-Benutzung#installation-eines-zertifikats-einer-privaten-pki).
* **Aktuell bleiben:** OpenCCU regelmäßig [aktualisieren](#firmware-updateupgrade), da Sicherheitskorrekturen ausschließlich für die jeweils aktuelle Version bereitgestellt werden.

Sicherheitslücken können gemäß der [Security Policy](https://github.com/OpenCCU/OpenCCU/blob/master/SECURITY.md) über den [Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues) gemeldet werden.

## CCU-Addons / Zusatzsoftware

Folgende CCU-Add-on-Pakete sind mit OpenCCU voll- oder mit Einschränkungen kompatibel. Die Installation erfolgt über **Einstellungen → Systemsteuerung → Zusatzsoftware** und funktioniert in allen OpenCCU-Varianten (inkl. Container und Home Assistant App) gleichermaßen. Auf ARM64-Systemen sind auch für 32-Bit-ARM (z. B. CCU2/CCU3) übersetzte Add-ons dank der integrierten 32-Bit-Unterstützung in der Regel lauffähig.

Die Spalte **Status** gibt den Pflegestand des jeweiligen Projekts wieder: _aktiv_ (Änderungen in den letzten zwei Jahren), _letzte Änderung JJJJ_ oder _archiviert_ (Projekt eingestellt).

| Add-on | ARM64<br/><sub>CCU3, ELV-Charly, Raspberry Pi,<br/>ODROID, Tinker Board 2</sub> | x86_64<br/><sub>Generic x86_64, OVA</sub> | Status | Bemerkung |
| --- | :---: | :---: | :---: | :--- |
| [CUxD](https://github.com/jens-maus/cuxd/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2023 | Eigenes Installationspaket für x86_64 |
| [XML-API](https://github.com/homematic-community/XML-API/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2023 |  |
| [hm_pdetect](https://github.com/homematic-community/hm_pdetect/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2023 |  |
| [E-Mail-Add-on](https://github.com/homematic-community/hm_email/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2023 |  |
| [CUxD-Highcharts](https://github.com/homematic-community/CUxD-Highcharts/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2019 |  |
| [HQ-WebUI](https://github.com/homematic-community/hq-webui/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2022 |  |
| [DB-Access](https://github.com/homematic-community/dbaccess/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2018 |  |
| [QuickAccess](https://github.com/homematic-community/quickaccess/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2018 |  |
| [Script-Parser](https://github.com/litti/scriptparser) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2020 |  |
| [WebMatic](https://github.com/ldittmar81/webmatic/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2020 |  |
| [Sonos-Player](https://github.com/homematic-community/hm-sonos/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2022 |  |
| [hm2mqtt](https://github.com/owagner/hm2mqtt/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2017 |  |
| [CCU-Historian](https://github.com/mdzio/ccu-historian/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | aktiv |  |
| [Philips Hue Add-on](https://github.com/j-a-n/homematic-addon-hue) | :heavy_check_mark: | :heavy_check_mark: | archiviert |  |
| [Velux Add-on](https://github.com/j-a-n/homematic-addon-velux) | :heavy_check_mark: | :heavy_check_mark: | archiviert |  |
| [LGTV Add-on](https://github.com/j-a-n/homematic-addon-lgtv) | :heavy_check_mark: | :heavy_check_mark: | archiviert |  |
| [homeputer CL Studio](http://www.cl-control.de/software-downloads.html) | :heavy_check_mark: | :heavy_exclamation_mark: | – | Kommerzielles Produkt |
| [Print / ProgrammeDrucken](https://github.com/homematic-community/hm-print/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2022 |  |
| [Check-MK](https://github.com/alexreinert/homematic_check_mk) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2018 | [Check-MK](https://checkmk.de/)-Agent-Plugin für das Monitoring von OpenCCU |
| [hm-tools](https://github.com/fhetty/hm-tools/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2023 |  |
| [JP-HB-Devices](https://github.com/jp112sdl/JP-HB-Devices-addon/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | aktiv |  |
| [HB-UW-Sen-THPL Universalsensor](https://github.com/jp112sdl/Wettersensor/tree/master/Contrib/CCURM) | :heavy_check_mark: | :heavy_check_mark: | letzte Änderung 2018 |  |
| [HB-TM-Devices](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn) | :heavy_check_mark: | :heavy_check_mark: | aktiv |  |
| [RedMatic](https://github.com/rdmtc/RedMatic/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | aktiv |  |
| [Redis Add-on](https://github.com/hobbyquaker/ccu-addon-redis) | :heavy_check_mark: | :heavy_exclamation_mark: | archiviert |  |
| [CCU-Jack](https://github.com/mdzio/ccu-jack/releases/latest) | :heavy_check_mark: | :heavy_check_mark: | aktiv | Pro Plattform ein Installationspaket |
| [Mosquitto](https://github.com/homematic-community/ccu-addon-mosquitto/releases/latest) | :heavy_check_mark: | :heavy_exclamation_mark: | aktiv |  |
| [HomeMatic Virtual Interface](https://github.com/thkl/Homematic-Virtual-Interface) | :heavy_check_mark: | :heavy_exclamation_mark: | archiviert |  |
| [ioBroker Add-on](https://github.com/zautrix/hm-iobroker) | :heavy_check_mark: | :heavy_exclamation_mark: | letzte Änderung 2019 |  |
| [HAP-HomeMatic](https://github.com/thkl/hap-homematic) | :heavy_check_mark: | ? | archiviert |  |
| [hm-watchdog](https://github.com/homematic-community/hm-watchdog) | :heavy_exclamation_mark: | :heavy_exclamation_mark: | – | Nicht mehr nötig, Funktionalität in OpenCCU integriert |

## Status-LED-Funktion

Je nach Hardware (Raspberry Pi, ODROID, ASUS Tinker Board 2, …) nutzt OpenCCU die **Board-LEDs** für Statusanzeigen, sofern OpenCCU direkt auf der Platine installiert ist.

**Beim Hoch-/Herunterfahren**
- **Grüne LED:** blinkt bei Zugriff auf die SD-Karte bzw. den verwendeten Datenträger.
- **Rote LED:** blinkt in regelmäßigen Abständen → System befindet sich im **administrativen Modus**.

**Im regulären Betrieb (System hochgefahren)**
- **Grüne LED:** **Heartbeat-Modus** – Pulsfrequenz steigt mit CPU-Auslastung bis hin zu Dauerlicht bei 100 % Auslastung.
- **Rote LED:** blinkt bei Zugriff auf die SD-Karte bzw. den verwendeten Datenträger.

**Nach ordnungsgemäßem Herunterfahren**
- **Grüne LED:** blinkt in regelmäßigen Abständen.
- **Rote LED:** leuchtet dauerhaft → System kann gefahrlos vom Strom getrennt werden.

**Recovery-System ordnungsgemäß gestartet**
- **Grüne LED:** blinkt bei Datenträgerzugriff.
- **Grüne LED:** Heartbeat-Modus (Auslastungsanzeige).

Bei den ODROID-Modellen übernimmt die blaue Status-LED die Funktion der grünen LED; eine rote LED steht dort nicht zur Verfügung. Die Nutzung der Board-LEDs bzw. der LEDs des Funkmoduls kann unter **Einstellungen → Systemsteuerung → Erweiterte Einstellungen → LED-Nutzung (Onboard)** bzw. **LED-Nutzung (Funkmodul)** deaktiviert werden.

Zusätzlich besitzen manche **Funkmodule** (z. B. `RPI-RF-MOD`, HomeMatic LAN-Gateway) LEDs mit gerätespezifischen Statusanzeigen.

### RPI-RF-MOD – LED-Statuscodes

| LED-Muster | Auslöser | Bedeutung |
| --- | --- | --- |
| Dauerhaft **gelb** | – | Zentrale startet |
| **Blau** langsam blinkend | Kein Internet & keine IP, aber Netzwerk-Link vorhanden | Netzwerkverbindung wird aufgebaut |
| **Gelb** schnell blinkend | Kein Internet, keine IP, kein Netzwerk-Link | Keine Verbindung zum Netzwerk/Router |
| Dauerhaft **blau** | – | Standardbetrieb, Netzwerkverbindung vorhanden |
| **Blau** schnell blinkend | Keine Internetverbindung (IP & Link vorhanden) | Internet nicht erreichbar |
| Dauerhaft **rot** | Dienst fehlt (`eq3configd`, `ReGaHss`, `ssdpd`, `HMIPServer`, `multimacd`, `rfd`) | System nicht bereit |
| **Blau/Gelb** abwechselnd | Internet verfügbar + Service-Meldung | WebUI-Service-Meldung (inkl. deaktivierter) oder Geräte-FW-Update vorhanden |
| **Blau/Rot** abwechselnd | Internet verfügbar + Alarm-Meldung | WebUI-Alarm-Meldung vorhanden |
| Dauerhaft **magenta** | – | Recovery-System erfolgreich gestartet |
| **Magenta** langsam blinkend | – | Recovery-System startet |
| **Magenta** schnell blinkend | – | Recovery-System gestartet, Firmware-Update läuft |
