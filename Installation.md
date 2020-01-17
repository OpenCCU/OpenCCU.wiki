Nachdem die notwendigen Hard- und Softwarevorraussetzungen für die Installation von _RaspberryMatic_ kontrolliert und entsprechend erfüllt wurden, kann man mittels der folgenden Abschnitte mit der eigentlichen Installation von RaspberryMatic fortfahren. Der Ablauf der Installation unterscheidet sich hierbei von der jeweilig eingesetzten Hardwareplattform, sodass in den folgenden Abschnitten die Installation für jede Hardwareplattform separat mittels Schritt-für-Schritt Anleitungen erklärt wird.

## Schnellstart

Für Ungeduldige bzw. für bereits fortgeschrittene CCU/HomeMatic/Linux Nutzer soll die folgende Schnellstart-Anleitung die prinzipiellen Schritte erklären die bei jeder Hardware-basierten Anleitung in ähnlichem Ablauf wiederzufinden sind um die RaspberryMatic Installation vorzunehmen:

**Bei Einsatz einer CCU3 Hardware:**
1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz` Archiv herunterladen.
2. In die WebUI der bereits gestarteten CCU3 einloggen.
3. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein standardmäßiges Firmware-Update unter `Choose File` auswählen und dann das Update via `Hochladen` starten.
4. Danach sollte dann RaspberryMatic auf der CCU3 Hardware installiert sein und kann verwendet werden.

**Bei Einsatz eines eigenen RaspberryPi/Tinkerboard:**
1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ZZZ.zip` Archiv herunterladen (ZZZ entspricht hierbei der eingesetzten Hardwareplattform - `rpiX` bzw. `tinkerboard`)
2. Das Archiv entsprechend mittels geeigneter Archivierungstools entpacken.
3. Die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "Etcher" auf eine geeignete SD-Karte mit mindestens 4 GB Größe flashen oder im Falle des Einsatzes eines "Tinkerboard S" kann nach Anschliessen des Tinkerboardes via USB auch das Image direkt auf die interne eMMC überspielt werden.
4. Die SD-Karte in den RaspberryPi/Tinkerboard stecken.
5. Ein passendes HomeMatic/homematicIP Funkmodul via GPIO oder USB anschliessen.
6. Danach den RaspberryPi/Tinkerboard an den Strom anschliessen und dann sollte RaspberryMatic entsprechend hochfahren.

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

Zusätzlich zu den Installationen auf echter Hardware gibt es auch die Möglichkeit RaspberryMatic in modernen Virtualisierungsumgebungen wie vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc. als virtuelle x86 Maschine zu installieren und zusammen mit einem passenden USB-basierten HomeMatic Funkmodul zu verwenden. Hierbei wird RaspberryMatic als sogenanntes `*.ova` Archiv herausgebracht das man in die gängigen Virtualisierungslösung mit wenigen Klick direkt importieren lassen kann. Dies soll im Folgenden für jede unterstützte Virtualisierungsplattform separat beschrieben werden:

* [vmWare ESXi](Installation-vmWare-ESXi)
* [Proxmox Virtual Environment](Installation-Proxmox-VE)
* [Oracle VirtualBox](Installation-VirtualBox)
* [Synology Virtual Machine Manager](Installation-Synology-VMM)
* [QNAP VirtualizationStation](Installation-QNAP-VirtualizationStation)
* [vmWare Workstation Player](Installation-vmWare-Workstation-Player)
* [QEmu/KVM](Installation-QEmu)

## Konfigurationsübernahme

Hat man die Grundinstallation auf der eigenen Hardware oder in seiner Virtualisierungsumgebung erfolgreich abgeschlossen und besitzt man bereits eine andere bzw. ältere CCU Zentrale der Firma eQ3/ELV, so kann man in den folgenden Abschnitten erfahren wie man seine bestehende Konfiguration übernehmen kann.

### Umstieg von CCU3

Auf Grund der weitreichenden Kompatibilität zwischen dem auf der CCU3 eingesetzten Betriebssystem/Firmware und RaspberryMatic sind bei Umstieg von einer CCU3 Firmware zu RaspberryMatic prinzipiell nur dann manuelle Anpassungen notwendig wenn man direkt von seiner CCU3 auf ein virtuelles RaspberryMatic System umsteigt.

Wenn man also anhand der [Installationsanleitung](Installation-CCU3) RaspberryMatic direkt auf seiner bestehenden CCU3 Hardware installieret hat, so sollte automatisch die Konfiguration samt installierter CCU-Addons übernommen worden sein und es sind keine weiteren Schritte notwendig. Wechselt man hingegen von der CCU3 Hardware zu einer anderen ARM-basierten Hardware (RaspberryPi, Tinkerboard) so kann man nach der frischen Grundinstallation auf dieser neuen Hardware das vorher via CCU3 WebUI exportierte Systembackup (`*.sbk`) in das neue RaspberryMatic via WebUI einspielen. Weitere Schritte sind dann nicht mehr notwendig.

Wechselt man hingegen von einer CCU3 zu einem virtuellen RaspberryMatic System so sollte man im folgenden Abschnitt dazu die notwendigen Zusatzinformationen finden.

### Umstieg zu virtuellem RaspberryMatic

### Umstieg von CCU2

### Umstieg von CCU1