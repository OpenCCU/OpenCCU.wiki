Nachdem die notwendigen Hard- und Softwarevorraussetzungen für die Installation von _RaspberryMatic_ kontrolliert und entsprechend erfüllt wurden, kann man mittels der folgenden Abschnitte mit der eigentlichen Installation von RaspberryMatic fortfahren. Der Ablauf der Installation unterscheidet sich hierbei von der jeweilig eingesetzten Hardwareplattform, sodass in den folgenden Abschnitten die Installation für jede Hardwareplattform separat mittels Schritt-für-Schritt Anleitungen erklärt wird.

## Schnellstart

Für Ungeduldige bzw. für bereits fortgeschrittene CCU/HomeMatic/Linux Nutzer soll die folgende Schnellstart-Anleitung die prinzipiellen Schritte erklären die bei jeder Hardware-basierten Anleitung in ähnlichem Ablauf wiederzufinden sind um die RaspberryMatic Installation vorzunehmen:

**Bei Einsatz einer CCU3 Hardware:**
1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz` Archiv herunterladen.
2. In die WebUI der bereits gestarteten CCU3 einloggen.
3. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein standardmäßiges Firmware-Update unter `Datei auswählen` auswählen und dann das Update via `Hochladen` starten.
4. Danach sollte dann RaspberryMatic auf der CCU3 Hardware installiert sein und kann verwendet werden.

**Bei Einsatz eines eigenen RaspberryPi/ELV-Charly oder Tinkerboard:**
1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ZZZ.zip` Archiv herunterladen (ZZZ entspricht hierbei der eingesetzten Hardwareplattform - `rpiX` bzw. `tinkerboard`, für ELV-Charly nutzt man `rpi3`)
2. Das Archiv entsprechend mittels geeigneter Archivierungstools entpacken.
3. Die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "[Etcher](https://www.balena.io/etcher/)" auf eine geeignete SD-Karte mit mindestens 4 GB Größe flashen oder im Falle des Einsatzes eines "Tinkerboard S" kann nach Anschliessen des Tinkerboardes via USB auch das Image direkt auf die interne eMMC überspielt werden.
4. Die SD-Karte in den RaspberryPi/ELV-Charly oder Tinkerboard stecken.
5. Ein passendes HomeMatic/homematicIP Funkmodul via GPIO oder USB anschliessen.
6. Danach den RaspberryPi/ELV-Charly oder Tinkerboard an den Strom anschliessen und dann sollte RaspberryMatic entsprechend hochfahren.

**Bei Einsatz einer Virtualisierungsumgebung (vmWare ESXi, Proxmox, VirtualBox, etc.):**
1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version als `RaspberryMatic-X.XX.XX.YYYYMMDD.ova` Datei herunterladen (nicht die `*.zip` Datei nutzen!)
2. In der Administrationsoberfläche der genutzten Virtualisierungsumgebung die heruntergeladene `*.ova` Datei direkt importieren und in den darauffolgenden Dialogen die Grundeinstellungen der virtuellen RaspberryMatic VM vornehmen.
3. Ein passendes HomeMatic/homematicIP Funkmodul via USB an die Host-Maschine anschliessen und an die RaspberryMatic VM durchreichen lassen.
4. Dann die VM starten und danach sollte dann RaspberryMatic normal hochfahren und via WebUI erreichbar sein.  

Detailliertere Installationsanleitungen für alle unterstützen Plattformen findet man in den folgenden Abschnitten.

## Grundinstallation (Hardware)

In den folgenden Abschnitte wird beschrieben wie man RaspberryMatic unter Einsatz dedizierter Hardware installieren und betreiben kann oder wie man es in einer Virtualisierungsumgebung in Betrieb nimmt.

* [CCU3](Installation-CCU3)
* [ELV-Charly](Installation-ELV-Charly)
* [RaspberryPi](Installation-RaspberryPi)
* [ASUS Tinkerboard](Installation-Tinkerboard)
* [Intel NUC](Installation-IntelNUC)

## Grundinstallation (Virtuell)

Zusätzlich zu den Installationen auf echter Hardware gibt es auch die Möglichkeit RaspberryMatic in modernen Virtualisierungsumgebungen wie vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc. als virtuelle x86 Maschine zu installieren und zusammen mit einem passenden [USB-basierten HomeMatic Funkmodul](Einleitung#vorraussetzungen) zu verwenden. Hierbei wird RaspberryMatic als sogenanntes `*.ova` Archiv herausgebracht das man in die gängigen Virtualisierungslösung mit wenigen Klick direkt importieren lassen kann. Dies soll im Folgenden für jede unterstützte Virtualisierungsplattform separat beschrieben werden:

* [Proxmox Virtual Environment](Installation-Proxmox-VE)
* [Home Assistant Add-on](Installation-HomeAssistant)
* [Docker Container (OCI)](Installation-Docker-OCI)
* [Linux Container (LXC)](Installation-LXC)
* [QEmu/KVM](Installation-QEmu)
* [Kubernetes/K8s](Installation-Kubernetes)
* [Synology Virtual Machine Manager](Installation-Synology-VMM)
* [QNAP VirtualizationStation](Installation-QNAP-VirtualizationStation)
* [UNRAID](Installation-UNRAID)
* [XCP-ng/XenServer](Installation-XCPng)
* [Oracle VirtualBox](Installation-VirtualBox)
* [vmWare ESXi](Installation-vmWare-ESXi)
* [vmWare Workstation Player](Installation-vmWare-Workstation-Player)
* [HyperV](Installation-HyperV)

## Konfigurationsübernahme

Hat man die Grundinstallation auf der eigenen Hardware oder in seiner Virtualisierungsumgebung erfolgreich abgeschlossen und besitzt man bereits eine andere bzw. ältere CCU Zentrale der Firma eQ3/ELV, so kann man in den folgenden Abschnitten erfahren wie man seine bestehende Konfiguration übernehmen kann.

### Umstieg von CCU3

Auf Grund der weitreichenden Kompatibilität zwischen dem auf der CCU3 eingesetzten Betriebssystem/Firmware und RaspberryMatic sind bei Umstieg von einer CCU3 Firmware zu RaspberryMatic prinzipiell nur dann manuelle Anpassungen notwendig wenn man direkt von seiner CCU3 auf ein virtuelles RaspberryMatic System umsteigt. Mehr Infos zum Umstieg auf ein virtuelles RaspberryMatic kann [hier](Installation#umstieg-zu-virtuellem-raspberryMatic) gefunden werden.

Wenn man also anhand der [Installationsanleitung](Installation-CCU3) RaspberryMatic direkt auf seiner bestehenden CCU3 Hardware installieret hat, so sollte automatisch die Konfiguration samt installierter CCU-Addons übernommen worden sein und es sind keine weiteren Schritte notwendig. Wechselt man hingegen von der CCU3 Hardware zu einer anderen ARM-basierten Hardware (RaspberryPi, Tinkerboard) so kann man nach der frischen Grundinstallation auf dieser neuen Hardware das vorher via CCU3 WebUI exportierte Systembackup (`*.sbk`) in das neue RaspberryMatic via WebUI einspielen. Weitere Schritte sind dann nicht mehr notwendig.

### Umstieg von CCU2

Möchte man von einer älteren CCU2 Zentrale mit Firmware Version 2.x auf RaspberryMatic umsteigen gibt es ein paar Dinge zu beachten. Wenn man die oberen Grundinstallationsschritte auf der neuen Hardware, bzw. für das virtuelle RaspberryMatic vorgenommen hat und das neue RaspberryMatic System prinzipiell funktioniert und man sich mit der WebUI verbinden kann, kann man sich an die Datenübernahme von seiner alten CCU2 (auch LXCCU, YAHM, piVCCU2) wie folgt machen:

1. Wenn man auf RaspberryMatic umsteigen möchte, sollte man zuerst sicherstellen, dass man die jeweils aktuellste CCU2 Firmwareversion verwendet bevor man sich an die Übernahme der Konfiguration (`*.sbk` Backup) von seiner alten CCU2 zu RaspberryMatic macht. Ansonsten könnte es beim Umstieg zu Problemen kommen wenn man z.B. hier von einer sehr alten CCU2 Version direkt auf die momentan aktuellste RaspberryMatic wechselt. Ein guter Ansatz ist hierbei, für den Umstieg eine Version von RaspberryMatic einzusetzen die der momentan aktuellsten CCU2 Firmware am nächsten kommt. So sollte man z.B. bei Einsatz der CCU2 2.59.7 Firmware zuerst die 3.59.6.20211009 Version für den Umstieg und im Anschluss dann (wenn es keine Probleme gegeben hat) auf die momentan aktuellste RaspberryMatic Version updaten. 
2. Auf der alten CCU2 mittels WebUI einloggen und unter `Einstellungen->Systemsteuerung->Sicherheit->Backup erstellen` ein Backup (`*.sbk`) der aktuellen Einstellungen/Konfiguration, etc. durchführen und sicher verwahren falls die folgenden Punkte zu einem Fehler führen.
3. Alle unter `Einstellungen->Systemsteuerung->Zusatzsoftware` gelisteten Zusatzpakete (CCU-Addons) notieren da diese später (nach fertiger Konfigurationsübernahme zu RaspberryMatic) manuell in einer RaspberryMatic-kompatiblen Version nachinstalliert werden müssen.
4. Nun unter `Einstellungen->Systemsteuerung->Zusatzsoftware` die Liste der Zusatzpakete/CCU-Addons durchgehen und grundsätzlich **ALLE** deinstallieren, jedoch die folgenden Addons hiervon ausnehmen da ansonsten deren Konfiguration mit gelöscht wird (diese können später unter Punkt 10 dann wieder "drüber" installiert werden):
   * [CUxD](https://github.com/jens-maus/cuxd)
   * [JP-HB-Devices-addon](https://github.com/jp112sdl/JP-HB-Devices-addon)
   * [HB-TM-Devices-AddOn](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn)
5. Erneut unter `Einstellungen->Systemsteuerung->Sicherheit->Backup` erstellen ein Backup (`*.sbk`) erstellen und dieses temporär aufbewahren.
6. Die alte CCU2 nun runterfahren und komplett vom Strom nehmen (_darf nicht parallel zu RaspberryMatic laufen!_).
7. Den Browser-Cache des aktuell genutzten Browsers komplett löschen, danach den Webbrowser neustarten.
8. Auf dem neuen RaspberryMatic mittels WebUI einloggen und unter `Einstellungen->Systemsteuerung->Sicherheit->Backup einspielen` das als letztes gesicherte Backup (ohne Zusatzsoftware/Addons) einspielen.
9. Nach dem durch das Backup einspielen erfolgte Neustart sollte man sich mit der RaspberryMatic WebUI wieder verbinden und dort als erstes unter `Einstellungen->Systemsteuerung->Zeit-/Positionseinstellungen->NTP-Server` die folgende NTP-Server Zeichenkette eingeben:
   ```
   0.de.pool.ntp.org 1.de.pool.ntp.org 2.de.pool.ntp.org 3.de.pool.ntp.org
   ```
   Dies stellt sicher das dann nach dem nächsten Reboot ein valider NTP Server eingetragen ist von dem die aktuelle Uhrzeit beim hochfahren bezogen werden kann.
10. Nun kann man über die WebUI die in Schritt 3 notierte Addonliste durchgehen und alle Addons in der jeweiligen [RaspberryMatic kompatiblen Version](Administration#ccu-addons--zusatzsoftware) installieren, um die vorherigen Funktionen wiederherzustellen.
11. Als letzten Schritt sollte RaspberryMatic erneut neustarten und danach die WebUI mit dem alten Passwort/Login Daten sowie allen HomeMatic Geräten, Programmen, etc. wieder zur Verfügung stehen. Falls dies wider erwarten nicht klappen sollte, kann man nun in seiner alten Installation das erste Backup (vor einer Deinstallation von Add-Ons) wieder zurückspielen und sollte den alten Stand wieder vorfinden. Bitte auch beachten, dass, abhängig von der existierenden Programmierung in seiner CCU, beim Hochfahren ein erhöhter DutyCycle (d.h. Funkauslastung) existieren kann und man mitunter >1h warten muss, bis Kommunikationsstörungen zu gewissen HomeMatic Geräten verschwinden.

### Umstieg von CCU1

Besitzt man immer noch eine alte CCU1 Hardware und möchte nun den großen Sprung von seiner CCU1 zu RaspberryMatic wagen, so gilt hierfür prinzipiell der selbe/ähnliche Ablauf wie beim [Umstieg von einer CCU2](Installation#umstieg-von-ccu2). Darüberhinaus ist es aber wichtig, dass man vor dem Umstieg auf die jeweils aktuellste 3.x.x RaspberryMatic Version zuerst sein CCU1 Systembackup (`*.sbk`) in die letzte 2.x.x RaspberryMatic Version installieren lässt. D.h. also: man sollte zuerst die letzte, als 2.x.x Version freigegebene, RaspberryMatic Version ([2.35.16.20180826](https://github.com/jens-maus/RaspberryMatic/releases/tag/2.35.16.20180826)) installieren, dann sein CCU1 Backup darin übernehmen, und danach diese 2.x.x Version von RaspberryMatic auf die jeweils aktuellste 3.x.x Version updaten.

Da hierbei jedoch auch nicht ganz ausgeschlossen werden kann, das es auf Grund des sehr großen Versionssprunges (CCU1 -> CCU3) zu gewissen Problemen kommen kann, wird empfohlen eine komplette Neueinrichtung (alle HomeMatic Geräte abmelden, werksresetten, an CCU3/RaspberryMatic frisch anlernen, frisch konfigurieren, etc.) besser in Erwägung zu ziehen und für die Zukunft dann am besten auf solch große Versionssprünge gänzlich zu verzichten und sein CCU/RaspberryMatic System regelmäßig aktuell zu halten.

### Umstieg zu virtuellem RaspberryMatic

Möchte man entweder von seiner älteren CCU2/CCU3 Zentrale oder aber von einem Hardware-basierten RaspberryMatic System direkt auf ein virtuelles RaspberryMatic System wechseln, so kann man hierbei wie folgt vorgehen:

1. Zuerst sollte man anhand der [Grundinstallationsanleitung](Installation#grundinstallation-virtuell) in seiner jeweiligen Virtualisierungsumgebung sicherstellen, das das neue virtuellen RaspberryMatic ordnungsgemäß hochfährt und die WebUI entsprechend erreichbar ist.
2. Danach sollte man in seiner alten Installation/Zentrale ein entsprechendes Systembackup unter `Einstellungen->Systemsteuerung->Sicherheit->Backup` erstellen und herunterladen lassen (*.sbk).
4. Nun unter `Einstellungen->Systemsteuerung->Zusatzsoftware` die Liste der Zusatzpakete/CCU-Addons durchgehen und grundsätzlich **ALLE** deinstallieren, jedoch die folgenden Addons hiervon ausnehmen da ansonsten deren Konfiguration mit gelöscht wird (diese können später unter Punkt 8 dann wieder "drüber" installiert werden):
   * [CUxD](https://github.com/jens-maus/cuxd)
   * [JP-HB-Devices-addon](https://github.com/jp112sdl/JP-HB-Devices-addon)
   * [HB-TM-Devices-AddOn](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn)
4. Danach erstellt man ein weiteres/neues Systembackup (`*.sbk`) und bewahrt dieses temporär auf.
5. Nun sollte man die alte CCU Zentrale deaktivieren bzw. vom Strom nehmen, da man nicht zwei CCU Zentralen mit gleicher Konfiguration in seiner Umgebung parallel laufen lassen sollte.
6. Falls man nicht bereits ein USB-basiertes Funkmodul (HB-RF-USB, HmIP-RFUSB, HM-CFG-USB2) mit seinem virtuellen RaspberryMatic System verbunden hat, sollte man das nun entsprechend der Installationsanleitung seiner Virtualisierungsumgebung tun.
7. Im WebUI des virtuellen RaspberryMatic Systems einloggen und das Systembackup (ohne CCU-Add-Ons) entsprechend wiederherstellen lassen.
8. Als letzten Schritt sollte man dann alle vorher manuell deinstallierten CCU Add-Ons wieder manuell installieren. Zu beachten gilt hierbei, dass man die Kompatibilität der CCU Addons bzw. x86 eines virtuellen RaspberryMatic vorher prüfen sollte.
9. Schlussendlich sollte das neue, virtuelle RaspberryMatic System, mit allen installierten CCU-Add-Ons, noch einmal final neugestartet werden. Bitte auch beachten, dass, abhängig von der existierenden Programmierung in seiner CCU, beim Hochfahren ein erhöhter DutyCycle (d.h. Funkauslastung) existieren kann und man mitunter >1h warten muss bis Kommunikationsstörungen zu gewissen HomeMatic Geräten verschwinden.