Nachdem die notwendigen [Hard- und Softwarevoraussetzungen](Einleitung#voraussetzungen) für die Installation von _OpenCCU_ geprüft und erfüllt wurden, kann mit der eigentlichen Installation fortgefahren werden. Der Ablauf unterscheidet sich je nach eingesetzter Hardwareplattform; daher wird die Installation für jede Plattform in den folgenden Abschnitten **separat als Schritt-für-Schritt-Anleitung** erläutert. Nutzer einer _CCU3_ bzw. _ELV-Charly_ können dabei alternativ auch die konservativer aktualisierte [OpenCCU-LTS](Einleitung#release-varianten) installieren.

## Schnellstart

Für Ungeduldige bzw. fortgeschrittene CCU-/Homematic-/Linux-Nutzer erklärt die folgende Schnellstart-Anleitung die grundlegenden Schritte, die sich in jeder plattformspezifischen Anleitung in ähnlicher Form wiederfinden:

**Bei Einsatz einer CCU3-Hardware:**
1. Unter [Releases](https://github.com/OpenCCU/OpenCCU/releases/latest) die aktuellste Version als `OpenCCU-X.XX.XX.YYYYMMDD-ccu3.tgz`-Archiv herunterladen (bzw. für OpenCCU-LTS unter [OpenCCU-LTS Releases](https://github.com/homematicip/OpenCCU-LTS/releases/latest) das `OpenCCU-LTS-X.XX.XX.YYYYMMDD-ccu3.tgz`-Archiv).
2. In die WebUI der laufenden CCU3 einloggen.
3. Unter `Einstellungen → Systemsteuerung → Zentralen-Wartung` die heruntergeladene `*.tgz`-Datei wie ein reguläres Firmware-Update über `Datei auswählen` wählen und anschließend über `Hochladen` starten.
4. Anschließend ist OpenCCU auf der CCU3-Hardware installiert und einsatzbereit.

> [!NOTE]
> Das `*-ccu3.tgz`-Archiv wird **nur für den erstmaligen Umstieg** von der originalen CCU3-Firmware benötigt. Alle späteren Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. mit dem `*-rpi3.zip`-Archiv.

**Bei Einsatz eines Einplatinencomputers (Raspberry Pi, ELV-Charly, ODROID, ASUS Tinker Board 2/2S) oder eines Generic x86_64/aarch64-Systems:**
1. Das passende Image auf eine geeignete microSD-Karte, einen USB-Stick bzw. eine SSD (mind. 8 GB) schreiben:
   * **Raspberry Pi:** Am einfachsten mit dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/): dort das verwendete Raspberry-Pi-Modell und anschließend _OpenCCU_ als Betriebssystem auswählen (unter _Other specific-purpose OS_ > _Home automation_).
   * **Alle Plattformen:** Unter [Releases](https://github.com/OpenCCU/OpenCCU/releases/latest) die aktuellste Version als `OpenCCU-X.XX.XX.YYYYMMDD-ZZZ.zip`-Archiv herunterladen, entpacken und die enthaltene `*.img`-Datei mit einem Imaging-Tool (z. B. Raspberry Pi Imager über „Eigenes Image“) schreiben. `ZZZ` entspricht dabei der Zielplattform:

     | Plattform | `ZZZ` |
     | --------- | ----- |
     | Raspberry Pi 5 | `rpi5` |
     | Raspberry Pi 4/400/CM4 | `rpi4` |
     | Raspberry Pi 3/3+/3 A+/CM3, Raspberry Pi Zero 2 W, ELV-Charly | `rpi3` |
     | ODROID-N2/N2+, ODROID-C4, ODROID-C2 | `odroid-n2`, `odroid-c4`, `odroid-c2` |
     | ASUS Tinker Board 2/2S | `tinkerboard2` |
     | Generic x86_64 (UEFI) | `generic-x86_64` |
     | Generic aarch64 (UEFI) | `generic-aarch64` |
2. Das Speichermedium in das Gerät stecken.
3. Ein passendes **Homematic / Homematic IP**-Funkmodul per GPIO oder USB anschließen.
4. Das Gerät mit Strom versorgen – OpenCCU startet und fährt hoch.

**Bei Einsatz einer Virtualisierungsumgebung (Proxmox VE, VMware ESXi, VirtualBox, etc.):**
1. Unter [Releases](https://github.com/OpenCCU/OpenCCU/releases/latest) die aktuellste Version als `OpenCCU-X.XX.XX.YYYYMMDD.ova` herunterladen (**nicht** die `*-ova.zip`-Datei, die nur für spätere Updates über die WebUI benötigt wird). Für Proxmox VE steht alternativ ein [Installationsskript](Installation-Proxmox-VE) zur Verfügung, für Hypervisoren auf ARM-Basis das `*-generic-aarch64.zip`-Image.
2. In der Administrationsoberfläche der Virtualisierungsumgebung die `*.ova`-Datei importieren und die Grundeinstellungen der virtuellen OpenCCU-VM vornehmen.
3. Ein passendes **Homematic / Homematic IP**-Funkmodul per USB an den Host anschließen und an die VM durchreichen (bzw. ein `HB-RF-ETH` über das Netzwerk anbinden).
4. Die VM starten – OpenCCU fährt hoch und ist anschließend über die WebUI erreichbar.

**Bei Einsatz als Container bzw. Home Assistant App:**
* **Docker/OCI:** Installation und Updates über das Skript `install-docker.sh`, siehe [Docker Container (OCI)](Installation-Docker-OCI).
* **LXC:** Installation und Updates über das Skript `install-lxc.sh`, siehe [Linux Container (LXC)](Installation-LXC).
* **Kubernetes:** Installation über den Helm-Chart `openccu`, siehe [Kubernetes/K8s](Installation-Kubernetes).
* **Home Assistant:** Installation der App „OpenCCU“ aus dem App-Repository „OpenCCU Apps“, siehe [Home Assistant App](Installation-HomeAssistant).

In den Container-Varianten erfolgen Updates über die jeweilige Plattform und nicht über die Updatefunktion der WebUI.

Detailliertere Installationsanleitungen für alle unterstützten Plattformen sind in den folgenden Abschnitten zu finden. Nach der Installation helfen die [ersten Schritte nach der Installation](#erste-schritte-nach-der-installation) bei der Grundeinrichtung.

## Grundinstallation (Hardware)

In den folgenden Abschnitten wird beschrieben, wie man OpenCCU auf dedizierter Hardware installiert und betreibt:

* [CCU3](Installation-CCU3)
* [ELV-Charly](Installation-ELV-Charly)
* [Raspberry Pi](Installation-RaspberryPi) – Raspberry Pi 5, Raspberry Pi 4/400/CM4, Raspberry Pi 3/3+/3 A+/CM3 sowie Raspberry Pi Zero 2 W
* [Hardkernel ODROID](Installation-ODROID) – ODROID-N2/N2+, ODROID-C4, ODROID-C2
* [ASUS Tinker Board 2/2S](Installation-Tinkerboard2)
* [Generic x86_64](Installation-Generic-x86_64) – handelsübliche x86_64-Systeme (z. B. Intel NUC) mit UEFI-Boot
* [Generic aarch64](Installation-Generic-x86_64) – handelsübliche ARM64-Systeme mit UEFI-Boot

## Grundinstallation (Virtuell)

Zusätzlich zur Installation auf echter Hardware kann OpenCCU in modernen Virtualisierungsumgebungen betrieben und zusammen mit einem passenden [USB- bzw. netzwerkbasierten Homematic-Funkmodul](Einleitung#voraussetzungen) verwendet werden:

* als **virtuelle Maschine** auf x86_64-Hypervisoren (z. B. Proxmox VE, VMware ESXi, VirtualBox, Synology VMM) mithilfe des `*.ova`-Archivs, das sich in gängigen Virtualisierungslösungen mit wenigen Klicks importieren lässt, bzw. auf ARM-basierten Hypervisoren mithilfe des `*-generic-aarch64.zip`-Images,
* als **Container** (Docker/OCI, LXC, Kubernetes) auf **amd64**- oder **arm64**-Hostsystemen,
* als **App** innerhalb von Home Assistant.

Im Folgenden wird dies für jede unterstützte Plattform separat beschrieben:

* [Proxmox Virtual Environment](Installation-Proxmox-VE)
* [Home Assistant App](Installation-HomeAssistant)
* [Docker Container (OCI)](Installation-Docker-OCI)
* [Linux Container (LXC)](Installation-LXC)
* [QEMU/KVM](Installation-QEmu)
* [Kubernetes/K8s](Installation-Kubernetes)
* [Synology Virtual Machine Manager](Installation-Synology-VMM)
* [QNAP Virtualization Station](Installation-QNAP-VirtualizationStation)
* [Unraid](Installation-UNRAID)
* [XCP-ng/XenServer](Installation-XCPng)
* [Oracle VirtualBox](Installation-VirtualBox)
* [VMware ESXi](Installation-vmWare-ESXi)
* [VMware Workstation Player](Installation-vmWare-Workstation-Player)
* [Hyper-V](Installation-HyperV)

## Konfigurationsübernahme

Nach erfolgreicher Grundinstallation auf eigener Hardware oder in einer Virtualisierungsumgebung – und sofern bereits eine andere bzw. ältere CCU-Zentrale von eQ-3/ELV vorhanden ist – zeigen die folgenden Abschnitte, wie die bestehende Konfiguration übernommen werden kann.

### Umstieg von CCU3

Aufgrund der weitreichenden Kompatibilität zwischen dem auf der CCU3 eingesetzten Betriebssystem/Firmware und OpenCCU sind beim Umstieg von einer CCU3-Firmware zu OpenCCU in der Regel nur dann manuelle Anpassungen nötig, wenn direkt auf ein **virtuelles** OpenCCU-System gewechselt wird. Mehr Infos zum Wechsel auf ein virtuelles OpenCCU finden sich [hier](#umstieg-zu-virtuellem-openccu).

Wenn OpenCCU gemäß der [Installationsanleitung](Installation-CCU3) direkt auf der bestehenden CCU3-Hardware installiert wurde, sollte die Konfiguration **inklusive** installierter CCU-Add-ons automatisch übernommen worden sein – weitere Schritte sind nicht erforderlich. Wechselt man hingegen von der CCU3-Hardware zu einer anderen Hardwareplattform (z. B. Raspberry Pi, ODROID), kann nach der frischen Grundinstallation das zuvor über die CCU3-WebUI exportierte System-Backup (`*.sbk`) über die OpenCCU-WebUI eingespielt werden. Weitere Schritte sind dann nicht mehr notwendig.

### Umstieg von CCU2

Beim Umstieg von einer älteren **CCU2** mit Firmware-Version 2.x auf OpenCCU sind einige Punkte zu beachten. Da ein direkter Wechsel von einer CCU2-Firmware auf eine aktuelle OpenCCU-Version Probleme verursachen kann, erfolgt die Übernahme in zwei Etappen über eine **Zwischenversion**, deren Versionsstand der aktuellsten CCU2-Firmware am nächsten kommt. Dies gilt auch für **LXCCU**, **YAHM** und **piVCCU2**:

1. Vor der Übernahme der Konfiguration sicherstellen, dass auf der **alten CCU2** die **aktuellste CCU2-Firmware** (2.59.7) installiert ist.
2. Auf der alten CCU2 in die WebUI einloggen und unter `Einstellungen → Systemsteuerung → Sicherheit → Backup erstellen` ein Backup (`*.sbk`) der Konfiguration erstellen und sicher aufbewahren.
3. Unter `Einstellungen → Systemsteuerung → Zusatzsoftware` alle gelisteten Zusatzpakete (CCU-Add-ons) **notieren**, da diese später (nach der Konfigurationsübernahme zu OpenCCU) manuell in einer OpenCCU-kompatiblen Version nachinstalliert werden müssen.
4. Nun unter `Einstellungen → Systemsteuerung → Zusatzsoftware` die Liste der Zusatzpakete/CCU-Add-ons durchgehen und **alle** deinstallieren. **Ausnahmen** (nicht deinstallieren, da sonst Konfiguration verloren geht; diese können später in Schritt 13 wieder installiert werden):
   * [CUxD](https://github.com/jens-maus/cuxd)
   * [JP-HB-Devices-addon](https://github.com/jp112sdl/JP-HB-Devices-addon)
   * [HB-TM-Devices-AddOn](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn)
5. Erneut unter `Einstellungen → Systemsteuerung → Sicherheit → Backup erstellen` ein weiteres Backup (`*.sbk`) erstellen und temporär aufbewahren.
6. Die alte CCU2 **herunterfahren** und **vom Strom trennen** (_darf nicht parallel zu OpenCCU laufen!_).
7. Die **Zwischenversion [3.59.6.20211009](https://github.com/OpenCCU/OpenCCU/releases/tag/3.59.6.20211009)** (damals noch unter dem Namen „RaspberryMatic“ veröffentlicht) installieren – z. B. als temporäre virtuelle Maschine mithilfe der dort bereitgestellten `*.ova`-Datei oder auf einer separaten SD-Karte – und das in Schritt 5 erstellte Backup (**ohne Add-ons**) unter `Einstellungen → Systemsteuerung → Sicherheit → Backup einspielen` einspielen.
8. Nach dem durch das Backup ausgelösten Neustart prüfen, ob die Konfiguration (Geräte, Programme, Systemvariablen) vollständig übernommen wurde, und anschließend in der Zwischenversion unter `Einstellungen → Systemsteuerung → Sicherheit → Backup erstellen` ein **neues Backup** (`*.sbk`) erstellen.
9. Die Zwischenversion herunterfahren.
10. Den **Browser-Cache** des genutzten Browsers vollständig löschen und den Browser **neu starten**.
11. In der WebUI der frisch installierten, **aktuellen** OpenCCU einloggen und unter `Einstellungen → Systemsteuerung → Sicherheit → Backup einspielen` das in Schritt 8 erstellte Backup einspielen.
12. Nach dem durch das Backup ausgelösten Neustart wieder mit der WebUI verbinden und unter `Einstellungen → Systemsteuerung → Zeit-/Positionseinstellung → NTP-Server` prüfen, dass gültige NTP-Server eingetragen sind, z. B.:
    ```
    0.de.pool.ntp.org 1.de.pool.ntp.org 2.de.pool.ntp.org 3.de.pool.ntp.org
    ```
13. Über die WebUI die in Schritt 3 notierte Add-on-Liste durchgehen und alle Add-ons in der jeweiligen **[OpenCCU-kompatiblen Version](Administration#ccu-addons--zusatzsoftware)** installieren, um die vorherigen Funktionen wiederherzustellen.
14. Abschließend OpenCCU **erneut neu starten**. Danach sollten Anmeldung und WebUI mit den bisherigen Zugangsdaten sowie alle Homematic-Geräte, Programme usw. wieder zur Verfügung stehen. Falls dies **wider Erwarten** nicht klappt, kann in der alten CCU2 das **erste Backup** (vor der Add-on-Deinstallation) zurückgespielt werden. Bitte beachten: abhängig von der vorhandenen Programmierung kann nach dem Start ein erhöhter **Duty Cycle** (d. h. Funkauslastung) auftreten. Es kann u. U. **> 1 h** dauern, bis Kommunikationsstörungen zu bestimmten Homematic-Geräten verschwinden.

### Umstieg von CCU1

Aufgrund des sehr großen Versionssprungs von einer **CCU1** zu einer aktuellen OpenCCU wird eine **komplette Neueinrichtung** empfohlen (alle Homematic-Geräte abmelden, Werksreset durchführen, an OpenCCU neu anlernen und neu konfigurieren).

> [!NOTE]
> Alternativ kann versucht werden, das **CCU1-System-Backup (`*.sbk`)** zunächst in die letzte 2.x.x-Version **[2.35.16.20180826](https://github.com/OpenCCU/OpenCCU/releases/tag/2.35.16.20180826)** (damals noch unter dem Namen „RaspberryMatic“ veröffentlicht) einzuspielen und anschließend analog zum [Umstieg von CCU2](#umstieg-von-ccu2) über die dort genannte Zwischenversion auf eine aktuelle OpenCCU zu wechseln. Dieser Weg ist erfahrungsgemäß jedoch fehleranfällig.

### Umstieg zu virtuellem OpenCCU

Möchte man von einer älteren CCU2/CCU3 oder von einem hardwarebasierten OpenCCU direkt auf ein **virtuelles** OpenCCU wechseln – oder generell OpenCCU auf eine andere Plattform umziehen (z. B. von einem Raspberry Pi auf Proxmox VE oder von einer SD-Karte auf eine SSD) – geht man wie folgt vor:

1. Zuerst gemäß der jeweiligen **[Grundinstallationsanleitung](#grundinstallation-virtuell)** sicherstellen, dass das neue OpenCCU **ordnungsgemäß hochfährt** und die WebUI erreichbar ist.
2. In der alten Installation/Zentrale unter `Einstellungen → Systemsteuerung → Sicherheit → Backup erstellen` ein System-Backup (`*.sbk`) erstellen und herunterladen.
3. Unter `Einstellungen → Systemsteuerung → Zusatzsoftware` die Liste der Zusatzpakete/CCU-Add-ons durchgehen und **alle** deinstallieren. **Ausnahmen** (nicht deinstallieren, da sonst Konfiguration verloren geht; diese können später in Schritt 8 wieder installiert werden):
   * [CUxD](https://github.com/jens-maus/cuxd)
   * [JP-HB-Devices-addon](https://github.com/jp112sdl/JP-HB-Devices-addon)
   * [HB-TM-Devices-AddOn](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn)
4. Ein **weiteres** Backup (`*.sbk`) erstellen und temporär aufbewahren.
5. Die alte CCU-Zentrale deaktivieren bzw. vom Strom trennen – **keine** zwei CCU-Zentralen mit **identischer Konfiguration** parallel betreiben!
6. Falls noch kein USB- bzw. netzwerkbasiertes Funkmodul (z. B. `HB-RF-USB-2`, `HmIP-RFUSB`, `HB-RF-ETH`) mit dem neuen OpenCCU verbunden ist, dies entsprechend der Installationsanleitung der jeweiligen Plattform nachholen.
7. In der WebUI des neuen OpenCCU einloggen und das Backup (**ohne Add-ons**) einspielen.
8. Anschließend alle zuvor manuell deinstallierten CCU-Add-ons wieder installieren. **Wichtig:** vorher prüfen, ob die Add-ons für die **Zielarchitektur** (x86_64 bzw. aarch64) verfügbar sind. Für 32-Bit-ARM übersetzte Add-ons sind auf 64-Bit-ARM-Systemen dank der integrierten 32-Bit-Unterstützung in der Regel weiterhin lauffähig, auf x86_64-Systemen jedoch nicht.
9. Abschließend das neue OpenCCU **neu starten**. Hinweis: abhängig von der vorhandenen Programmierung kann nach dem Start ein erhöhter **Duty Cycle** (d. h. Funkauslastung) auftreten. Es kann u. U. **> 1 h** dauern, bis Kommunikationsstörungen zu bestimmten Homematic-Geräten verschwinden.

### Migration von FHEM

Möchte man für die Steuerung seiner Homematic / Homematic IP Geräte von der inzwischen stark veralteten FHEM-Hausautomationsplattform direkt auf OpenCCU wechseln, so kann man hierfür die separate [Migration von FHEM](Migration-FHEM)-Kurzanleitung in diesem Dokumentationswiki nutzen.

### Migration von RaspberryMatic

Durch die im Oktober 2025 mit Version [3.83.6.20251025](https://github.com/OpenCCU/OpenCCU/releases/tag/3.83.6.20251025) erfolgte Umbenennung von „RaspberryMatic“ zu „OpenCCU“ – einschließlich interner Umstellungen in der Firmware – ist der Wechsel **nicht** per automatischem Update möglich. D. h.: Wer eine bestehende RaspberryMatic-Installation auf OpenCCU „updaten“ möchte, muss dies **einmalig manuell** durchführen.

Bei Installationen auf Hardware (Raspberry Pi, CCU3, ELV-Charly, ODROID, etc.) bzw. als virtuelle Maschine (OVA) wie folgt vorgehen:
1. Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases)** das passende Update-Archiv für die aktuell genutzte Plattform herunterladen (z. B. `OpenCCU-X.XX.XX.YYYYMMDD-rpi3.zip` für CCU3/ELV-Charly/Raspberry Pi 3 oder `OpenCCU-X.XX.XX.YYYYMMDD-ova.zip` für virtuelle Maschinen).
2. In der RaspberryMatic-WebUI `Einstellungen → Systemsteuerung → Zentralen-Wartung → Datei auswählen …` öffnen, das Archiv hochladen und das Firmware-Update starten.
3. Nach dem erfolgreichen Update ist OpenCCU installiert. **Künftige Updates** lassen sich wieder wie gewohnt über die **automatische Updatefunktion** einspielen.

> [!IMPORTANT]
> Da seit Version 3.87.6.20260509 das Root-Dateisystem beim Update automatisch auf 2 GB vergrößert wird und alle RaspberryMatic-Versionen älter als die dafür vorausgesetzte Version 3.87.6.20260313 sind, muss das Update **ggf. zweimal** durchgeführt werden, bis OpenCCU korrekt installiert ist. Vorher unbedingt ein Backup (`*.sbk`) erstellen und herunterladen. Plattformen, die von OpenCCU nicht mehr unterstützt werden (z. B. Raspberry Pi 2, ASUS Tinker Board), können nicht auf OpenCCU aktualisiert werden.

Bei den Container-Varianten gilt:
* **Docker/OCI:** Das Skript `install-docker.sh` gemäß der [Installationsanleitung](Installation-Docker-OCI) erneut ausführen. Es verwendet denselben Container- (`ccu`) und Volume-Namen (`ccu_data`) wie bisher, ersetzt dabei aber das bisherige RaspberryMatic-Image durch das OpenCCU-Image `ghcr.io/openccu/openccu`. Die Konfiguration bleibt erhalten.
* **LXC:** Einen neuen OpenCCU-Container gemäß der [Installationsanleitung](Installation-LXC) installieren und die Konfiguration per Backup (`*.sbk`) aus dem alten RaspberryMatic-Container übernehmen.
* **Kubernetes:** Auf den Helm-Chart `openccu` gemäß der [Installationsanleitung](Installation-Kubernetes) wechseln und die Konfiguration per Backup (`*.sbk`) übernehmen.

#### Migration des RaspberryMatic HA-Add-ons

Auch beim Home-Assistant-Add-on ist kein automatischer Wechsel von „RaspberryMatic“ zur neuen Home Assistant App „OpenCCU“ möglich. Daher muss man einmalig die Umstellung wie folgt manuell vornehmen:

> [!WARNING]
> <img src="images/ha/ha-addon-rm-repair-issue.png" height="150px" align="right">
> Bitte beachten, dass Home Assistant aufgrund der Umbenennung von „RaspberryMatic“ zu „OpenCCU“ unter Umständen warnen kann, dass das „RaspberryMatic HA-Add-on“ aus dem Repository entfernt wurde. Solange die Migration zu OpenCCU noch nicht abgeschlossen ist, den „Repair Issue“-Dialog **nicht** mit „Submit“ oder „OK“ bestätigen, sondern über das „X“ oben links schließen.

Die Umstellung erfolgt einmalig manuell wie folgt:

1. Im laufenden **RaspberryMatic-Add-on** ein **manuelles Backup** in der CCU-WebUI unter `Einstellungen → Systemsteuerung → Sicherheit → Backup-Verwaltung` erstellen und als `*.sbk` herunterladen.
   > **HINWEIS**
   > Falls das RaspberryMatic-Add-on bereits vor Inbetriebnahme der neuen OpenCCU App deinstalliert oder gelöscht wurde, kann man versuchen, das letzte automatische Konfigurations-Backup (`*.sbk`) unter `/backup/raspberrymatic` mithilfe der [Anleitung zum Download von Konfigurationsbackups aus Home Assistant](Administration#home-assistant-app-backupopenccu) herunterzuladen.
2. Das **RaspberryMatic-Add-on stoppen**, **Autostart deaktivieren** und die im Add-on freigegebenen **Port-Einstellungen** notieren.
3. Die **OpenCCU App** zusätzlich in **Home Assistant** **installieren**.
4. Für die OpenCCU App **Autostart** und **Seitenleistenanzeige** aktivieren sowie die zuvor notierten **Freigabe-Ports** in der App-Konfiguration wieder einrichten. **Wichtig:** Ohne freigegebene Ports kann die Home-Assistant-Integration später keine Verbindung zu OpenCCU herstellen.
5. Die **OpenCCU App starten** und in der **WebUI anmelden** (die zu setzenden Einstellungen werden im nächsten Schritt durch das Backup überschrieben).
6. Unter `Einstellungen → Systemsteuerung → Sicherheit → Backup-Verwaltung` das zuvor erstellte **SBK-Backup** einspielen.
7. In Home Assistant unter den Einstellungen der OpenCCU App den **Hostnamen** notieren (z. B. `xxxxxx-openccu`).
8. In Home Assistant unter `Einstellungen → Geräte & Dienste → Homematic(IP) Local for OpenCCU` auswählen und das Zahnrad zum Konfigurieren anklicken. Dort den Hostnamen von **`xxxxxx-raspberrymatic`** auf **`xxxxxx-openccu`** ändern. Der Name des Hubs ändert sich danach automatisch in „OpenCCU“.
9. **Home Assistant neu starten**. Wenn alles funktioniert, das alte **RaspberryMatic-Add-on** entfernen (inkl. **„Daten löschen“**).
10. Falls danach nicht alle Geräte mit Namen gefunden werden, in Home Assistant unter `Entwicklerwerkzeuge → Aktionen` die Aktion `homematicip_local.clear_cache` ausführen und die Integration neu laden.

## Erste Schritte nach der Installation

Nach der erfolgreichen Installation bzw. Konfigurationsübernahme empfehlen sich folgende Schritte zur Grundeinrichtung:

1. **WebUI aufrufen:** Die WebUI ist im Webbrowser unter `http://openccu/` (Standard-Hostname) bzw. über die IP-Adresse des Systems erreichbar. Die IP-Adresse lässt sich z. B. in der Geräteübersicht des eigenen Routers ermitteln. Bei der Home Assistant App erfolgt der Zugriff über die Seitenleiste von Home Assistant.
2. **Passwort setzen:** Unter `Einstellungen → Benutzerverwaltung` für den Benutzer `Admin` ein sicheres Passwort vergeben. Ohne Passwort ist die WebUI für jeden im lokalen Netzwerk ohne Anmeldung zugänglich.
3. **Zeit und Standort prüfen:** Unter `Einstellungen → Systemsteuerung → Zeit-/Positionseinstellung` Zeitzone, Standort (für Astro-Funktionen) und NTP-Server kontrollieren.
4. **Backups einrichten:** Regelmäßige Backups der Konfiguration erstellen bzw. das [automatische Backup](Administration#automatisches-backup-cronbackup) einrichten.
5. **Aktuell bleiben:** OpenCCU regelmäßig [aktualisieren](Administration#firmware-updateupgrade). Verfügbare Updates werden auf der Startseite der WebUI angezeigt.

> [!NOTE]
> Die WebUI und alle CCU-Dienste sind standardmäßig nur aus lokalen/privaten Netzen erreichbar (siehe [Sicherheitshinweise](Administration#sicherheitshinweise)). Für einen Fernzugriff sollte keine Port-Weiterleitung im Router eingerichtet, sondern stattdessen ein VPN (z. B. das integrierte Tailscale) verwendet werden.
