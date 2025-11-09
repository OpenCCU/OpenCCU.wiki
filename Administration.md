## Firmware Update/Upgrade

### Firmware‑Update über die WebUI

**Wichtig:** Vor **jedem** Update/Upgrade ein [Backup erstellen](#backup--restore) und sicher aufbewahren.

Ein reguläres Firmware‑Update/Upgrade erfolgt analog zu CCU2/CCU3 wie folgt:

1. Auf der vorhandenen OpenCCU‑Installation in der WebUI anmelden und unter **Einstellungen → Systemsteuerung → Sicherheit → Backup erstellen** ein Backup der aktuellen Konfiguration erzeugen. Die heruntergeladene `*.sbk`‑Datei sicher verwahren.
2. Unter **Einstellungen → Systemsteuerung → Zentralen‑Wartung → Herunterladen** zur **[Download‑Seite](https://github.com/OpenCCU/OpenCCU/releases/latest)** wechseln und die **passende** Update‑Datei für die eingesetzte Plattform herunterladen.  
   **Achtung:** Unbedingt die korrekte Datei für die Zielplattform auswählen.
3. Unter **Einstellungen → Systemsteuerung → Zentralen‑Wartung → Heruntergeladene Software auswählen** die **ZIP‑Datei** auswählen und anschließend **Hochladen**.  
   **Achtung:** Wirklich die **`*.zip`** hochladen – **kein** entpacktes Archiv.
4. Je nach Netzwerkverbindung kann das Hochladen **10–60 Minuten** dauern.  
   **Achtung:** Browser/Tab währenddessen **nicht** schließen oder neu laden.
5. Nach Abschluss des Uploads mit **Start Update** das Update auslösen. Der Vorgang kann mehrere Minuten dauern und ggf. **mehrere Neustarts** erfordern. Bei Bedarf nach einigen Minuten die WebUI aktualisieren; es erscheint eine Statusseite zum Firmware‑Update oder eine Aufforderung, bis zum Neustart zu warten.
6. Nach erfolgreichem Update erscheint wieder der WebUI‑Login. Ein zusätzlicher Indikator für ein gestartetes System ist (bei Raspberry Pi/Tinker Board) die **grüne Board‑LED**, die im **Heartbeat‑Modus** pulsiert. Bei NUC/OVA hilft ggf. ein Blick auf die Konsole.

Treten nach dem Update Darstellungs‑/Funktionsprobleme in der WebUI auf, bitte den **Browser‑Cache leeren**.

### Vorgehen bei fehlgeschlagenem Update/Upgrade

Schlägt ein Update/Upgrade **wider Erwarten** fehl, kann es über das **Recovery‑System** durchgeführt werden. Dazu unter **Einstellungen → Systemsteuerung → Zentralen‑Wartung → In Recovery‑Modus neu starten** den Neustart auslösen. Anschließend ist die Recovery‑WebUI erreichbar, über die administrative Aktionen – inkl. Firmware‑Update – möglich sind.

Funktioniert auch dieser Weg nicht, bleibt jederzeit die **Neuinstallation** (z. B. beim Raspberry Pi/Tinker Board mit neuer SD‑Karte, bei OVA mithilfe einer neuen VM) gemäß **[Installation](Installation)**. Danach kann das zuvor gesicherte Backup über **Einstellungen → Systemsteuerung → Sicherheit → Backup** wiederhergestellt werden.

## Backup & Restore

Ein Backup enthält alle Nutzungs‑/Konfigurationsdaten der OpenCCU (Programme, Einstellungen usw.) **inklusive** installierter CCU‑Add‑ons. Durch Einspielen eines Backups lässt sich rasch ein funktionsfähiger Zustand wiederherstellen.

**Hinweis:** Backups **regelmäßig** erstellen – mindestens **vor und nach größeren Änderungen** sowie **vor jedem Update**.

### Backup

#### Manuelles Backup über die WebUI

1. In der WebUI anmelden.
2. Zu **Einstellungen → Systemsteuerung → Sicherheit** navigieren.
3. **Backup erstellen** auswählen.  
   Je nach Größe und Hardware benötigt die Erstellung einige Sekunden bis mehrere Minuten. Währenddessen die WebUI bzw. den Tab **nicht verlassen**.
4. Nach Abschluss bietet der Browser die Datei zum Download an – anschließend **sicher archivieren**.

#### Manuelles Backup über die Kommandozeile (SSH)

Voraussetzung: Ein **USB‑Datenträger** (unterstütztes Dateisystem) ist eingesteckt **oder** ein externer Speicher (z. B. NAS via NFS/CIFS) ist gemountet.

1. SSH in der WebUI unter **Einstellungen → Systemsteuerung → Sicherheit** aktivieren und ein Passwort setzen.
2. Als Benutzer `root` per SSH oder lokal an der Konsole anmelden.
3. Backup mit folgendem Befehl in ein Zielverzeichnis erstellen:
   ```
   /bin/createBackup.sh <BACKUPDIR>
   ```
   `<BACKUPDIR>` z. B. durch `/mnt/usb0` ersetzen.

### Automatisches Backup (CronBackup)

Im Normalfall erzeugt OpenCCU jede Nacht ein automatisches Konfigurations- und Datenbackup und legt es je nach eingesetztem System (Hardware- oder Virtualisierungssystem) und korrektem Vorhandensein des mitunter notwendigen Datenträgers in einem vordefinierten Backupverzeichnis **jede Nacht um 00:07** ab. Wenn dies nicht gewünscht ist kann diese Funktion jedoch via `Einstellungen -> Systemsteuerung -> Erweiterte Einstellungen -> Automatische Backups` deaktiviert werden. Des Weiteren können unter `Erweiterte Einstellungen` auch ein ggf. alternatives Backupverzeichnis sowie die maximale Anzahl von in diesem Pfad aufzubewahrenden Backups definiert werden. Bei diesem Backupverzeichnis kann es sich auch im ein z.B. via NFS oder CIFS Protokoll angebundenes Netzwerklaufwerk eines NAS-Systems oder ähnliches handeln.

#### Auf angeschlossenem USB‑Stick

Ist dauerhaft ein USB‑Datenträger mit unterstütztem Dateisystem (FAT32, NTFS, ext4, F2FS) an das Hardwaresystem (z.B. RaspberryPi, CCU3, etc.) angeschlossen auf dem OpenCCU exklusiv läuft, so erstellt OpenCCU automatisch ein Backup und legt es dort ab.

#### Home-Assistant Add-on (/backup/openccu)

Betreibt man OpenCCU als HomeAssistant Add-on so werden die automatischen Konfigurationsbackups innerhalb von HomeAssistant unter dessen vorkonfiguriertem Backupfad (intern: `/backup/openccu`) abgelegt.

Wenn man auf diese innerhalb von HomeAssistant erstellten OpenCCU Konfigurationsbackups zugreifen möchte, so muss man hierfür wie folgt vorgehen:

1. **Advanced SSH & Web Terminal Add-on** installieren  
   Damit man die Konfigurationsbackup via SCP oder SFTP von seiner HomeAssistant Zentrale herunterladen kann muss man als erstes das sogenannte `Advanced SSH & Web Terminal` Add-on vom HomeAssistant Community Add-ons store installieren:
   ![](images/ha/ha-addon-backup-step0.png)

2. **SCP/SFTP aktivieren**  
   Um im späteren Verlauf die Konfigurationsbackupdateien (`*.sbk`) von HomeAssistant via SCP oder SFTP herunterladen zu können muss man im Add-on noch den Nutzername auf `root` ändern, ein Passwort vergeben sowie die `sftp` Option einschalten:
   ![](images/ha/ha-addon-backup-step1.png)

3. **sbk-Backup mit SCP/SFTP-Client herunterladen**  
   Nachdem der SCP/SFTP Zugang im SSH Add-on freigeschalten ist, kann man nun mit einem geeigneten SCP/SFTP Client sich mit dem Home Assistant Host verbinden und z.B. via `scp` Kommando die `*.sbk` Datei von einem anderen System herunterladen:
   ![](images/ha/ha-addon-backup-step2.png)

## Restore / Wiederherstellung

### Restore über die WebUI

1. In der WebUI anmelden.
2. Zu **Einstellungen → Systemsteuerung → Sicherheit** navigieren.
3. Im Bereich **Backup‑Verwaltung** über **Durchsuchen** die gewünschte Backup‑Datei auswählen.
4. Mit **Backup einspielen** den Vorgang starten; die Übertragung kann einen Moment dauern.  
   **Zu beachten:** Wurde ein eigener **Sicherheitsschlüssel** vergeben, muss dieser eingegeben werden.
5. **System‑Backup einspielen** löst den Neustart aus und übernimmt das Backup.

### Restore über die Kommandozeile (SSH)

Die Backup‑Datei muss zuvor per **SCP** auf die OpenCCU kopiert oder auf einem **angeschlossenen/ eingebundenen Datenträger** (z. B. USB‑Stick, NFS‑Share) vorhanden sein.

1. Per SSH als Nutzer `root` anmelden.
2. Restore starten:
   ```
   /bin/restoreBackup.sh <PFAD_ZUM_BACKUP>
   ```
   Beispiel:  
   `/bin/restoreBackup.sh /mnt/usb0/OpenCCU-3.51.6.20200621-2020-07-22-0110.sbk`
3. Nach erfolgreichem Restore mit `reboot` neu starten.

Anschließend startet OpenCCU neu und spielt das ausgewählte Backup ein.

## CCU‑Add‑ons / Zusatzsoftware

Folgende CCU‑Add‑on‑Pakete sind für die verschiedenen Hardwarevarianten von OpenCCU voll‑ oder mit Einschränkungen kompatibel:

| Add‑on | min.<br/>Version | CCU3/ELV‑Charly<br/>Raspberry Pi/Tinker Board | Virtuell/OVA<br/>Intel NUC | Bemerkung |
| --- | :---: | :---: | :---: | :--- |
| [CUxD](https://github.com/jens-maus/cuxd/releases/latest) | 2.3.3 | :heavy_check_mark: | :heavy_check_mark: | Spezielle Version für x86 (Intel NUC & virtuell) |
| [XML‑API](https://github.com/jens-maus/XML-API/releases/latest) | 1.2.0 | :heavy_check_mark: | :heavy_check_mark: |  |
| [hm_pdetect](https://github.com/jens-maus/hm_pdetect/releases/latest) | 1.7 | :heavy_check_mark: | :heavy_check_mark: |  |
| [E‑Mail‑Add‑on](https://github.com/jens-maus/hm_email/releases/latest) | 1.6.8c | :heavy_check_mark: | :heavy_check_mark: |  |
| [CUxD‑Highcharts](https://github.com/homematic-community/CUxD-Highcharts/releases/latest) | 1.4.5 | :heavy_check_mark: | :heavy_check_mark: |  |
| [HQ‑WebUI](https://github.com/homematic-community/hq-webui/releases/latest) | 2.5.7 | :heavy_check_mark: | :heavy_check_mark: |  |
| [DB‑Access](https://github.com/jens-maus/dbaccess/releases/latest) | 2.0b4 | :heavy_check_mark: | :heavy_check_mark: |  |
| [QuickAccess](https://github.com/jens-maus/quickaccess/releases/latest) | 2.1b3 | :heavy_check_mark: | :heavy_check_mark: |  |
| [Script‑Parser](https://github.com/litti/scriptparser/releases/latest) | 1.8 | :heavy_check_mark: | :heavy_check_mark: |  |
| [WebMatic](https://github.com/ldittmar81/webmatic/releases/latest) | 2.2.3 | :heavy_check_mark: | :heavy_check_mark: |  |
| [Sonos‑Player](https://github.com/jens-maus/hm-sonos/releases/latest) | 2.7 | :heavy_check_mark: | :heavy_check_mark: |  |
| [hm2mqtt](https://github.com/owagner/hm2mqtt/releases/latest) | 0.18d | :heavy_check_mark: | :heavy_check_mark: |  |
| [CCU‑Historian](https://github.com/mdzio/ccu-historian/releases/latest) | 2.4.0 | :heavy_check_mark: | :heavy_check_mark: |  |
| [Philips Hue Add‑on](https://github.com/j-a-n/homematic-addon-hue) | 2.1.13 | :heavy_check_mark: | :heavy_check_mark: |  |
| [Velux Add‑on](https://github.com/j-a-n/homematic-addon-velux) | 0.9.15 | :heavy_check_mark: | :heavy_check_mark: |  |
| [LGTV Add‑on](https://github.com/j-a-n/homematic-addon-lgtv) | 0.8.12 | :heavy_check_mark: | :heavy_check_mark: |  |
| [homeputer CL Studio](http://www.cl-control.de/software-downloads.html) | ? | :heavy_check_mark: | :heavy_exclamation_mark: |  |
| [Print / ProgrammeDrucken](https://github.com/litti/hm-print/releases/latest) | 2.1 | :heavy_check_mark: | :heavy_check_mark: |  |
| [Check‑MK](https://github.com/alexreinert/homematic_check_mk) | 1.3.0 | :heavy_check_mark: | :heavy_check_mark: | [Check‑MK](https://checkmk.de/)‑Agent‑Plugin für das Monitoring von OpenCCU |
| [hm‑tools](https://github.com/fhetty/hm-tools/releases/latest) | 0.5.0 | :heavy_check_mark: | :heavy_check_mark: |  |
| [JP‑HB‑Devices](https://github.com/jp112sdl/JP-HB-Devices-addon/releases/latest) | – | :heavy_check_mark: | :heavy_check_mark: |  |
| [HB‑UW‑Sen‑THPL Universalsensor](https://github.com/jp112sdl/Wettersensor/tree/master/Contrib/CCURM) | – | :heavy_check_mark: | :heavy_check_mark: |  |
| [HB‑TM‑Devices](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn) | – | :heavy_check_mark: | :heavy_check_mark: |  |
| [RedMatic](https://github.com/rdmtc/RedMatic/releases/latest) | 7.1.1 | :heavy_check_mark: | :heavy_check_mark: | OVA/Intel‑NUC kompatibel ab 3.53.34.20201121 |
| [Redis Add‑on](https://github.com/hobbyquaker/ccu-addon-redis) | 3.2.11+0 | :heavy_check_mark: | :heavy_exclamation_mark: |  |
| [CCU‑Jack](https://github.com/mdzio/ccu-jack/releases/latest) | – | :heavy_check_mark: | :heavy_check_mark: | Pro Plattform ein Installationspaket |
| [Mosquitto](https://github.com/hobbyquaker/ccu-addon-mosquitto/releases/latest) | 1.5.8+2 | :heavy_check_mark: | :heavy_exclamation_mark: |  |
| [HomeMatic Virtual Interface](https://github.com/thkl/Homematic-Virtual-Interface) | – | :heavy_check_mark: | :heavy_exclamation_mark: |  |
| [ioBroker Add‑on](https://github.com/zautrix/hm-iobroker) | – | :heavy_check_mark: | :heavy_exclamation_mark: |  |
| [HAP‑HomeMatic](https://github.com/thkl/hap-homematic) | 0.0.11 | :heavy_check_mark: | ? |  |
| [hm‑watchdog](https://github.com/jens-maus/hm-watchdog) | – | :heavy_exclamation_mark: | :heavy_exclamation_mark: | Funktionalität in OpenCCU integriert |

## Status‑LED‑Funktion

Je nach Hardware (Raspberry Pi, Tinker Board, ODROID, …) nutzt OpenCCU die **Board‑LEDs** für Statusanzeigen, sofern OpenCCU direkt auf der Platine installiert ist.

**Beim Hoch‑/Herunterfahren**
- **Grüne LED:** blinkt bei Zugriff auf die SD‑Karte bzw. den verwendeten Datenträger.
- **Rote LED:** blinkt in regelmäßigen Abständen → System befindet sich im **administrativen Modus**.

**Im regulären Betrieb (System hochgefahren)**
- **Grüne LED:** **Heartbeat‑Modus** – Pulsfrequenz steigt mit CPU‑Auslastung bis hin zu Dauerlicht bei 100 % Auslastung.
- **Rote LED:** blinkt bei Zugriff auf die SD‑Karte bzw. den verwendeten Datenträger.

**Nach ordnungsgemäßem Herunterfahren**
- **Grüne LED:** blinkt in regelmäßigen Abständen.
- **Rote LED:** leuchtet dauerhaft → System kann gefahrlos vom Strom getrennt werden.

**Recovery‑System ordnungsgemäß gestartet**
- **Grüne LED:** blinkt bei Datenträgerzugriff.
- **Grüne LED:** Heartbeat‑Modus (Auslastungsanzeige).

Zusätzlich besitzen manche **Funkmodule** (z. B. `RPI‑RF‑MOD`, HomeMatic LAN‑Gateway) LEDs mit gerätespezifischen Statusanzeigen.

### RPI‑RF‑MOD – LED‑Statuscodes

| LED‑Muster | Auslöser | Bedeutung |
| --- | --- | --- |
| Dauerhaft **gelb** | – | Zentrale startet |
| **Blau** langsam blinkend | Kein Internet & keine IP, aber Netzwerk‑Link vorhanden | Netzwerkverbindung wird aufgebaut |
| **Gelb** schnell blinkend | Kein Internet, keine IP, kein Netzwerk‑Link | Keine Verbindung zum Netzwerk/Router |
| Dauerhaft **blau** | – | Standardbetrieb, Netzwerkverbindung vorhanden |
| **Blau** schnell blinkend | Keine Internetverbindung (IP & Link vorhanden) | Internet nicht erreichbar |
| Dauerhaft **rot** | Dienst fehlt (`eq3configd`, `ReGaHss`, `ssdpd`, `HMIPServer`, `multimacd`, `rfd`) | System nicht bereit |
| **Blau/Gelb** abwechselnd | Internet verfügbar + Service‑Meldung | WebUI‑Service‑Meldung (inkl. deaktivierter) oder Geräte‑FW‑Update vorhanden |
| **Blau/Rot** abwechselnd | Internet verfügbar + Alarm‑Meldung | WebUI‑Alarm‑Meldung vorhanden |
| Dauerhaft **magenta** | – | Recovery‑System erfolgreich gestartet |
| **Magenta** langsam blinkend | – | Recovery‑System startet |
| **Magenta** schnell blinkend | – | Recovery‑System gestartet, Firmware‑Update läuft |
