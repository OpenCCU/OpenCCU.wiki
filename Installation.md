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

#### vmWare ESXi
<img src="images/ova/esxi/esxi-schritt0.png" width="250px" align="right">

Setzt man als Virtualisierungsumgebung die Software "vmWare ESXi" ab Version 5.0 ein kann man mit folgender Anleitung eine Grundinstallation von RaspberryMatic in ESXi vornehmen:


1. **Download:** Für vmWare ESXi sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für ESXi lediglich einmalig die `*.ova` Datei.
2. **Anlegen einer neuen virtuellen Maschine unter ESXi:** Hierzu in das Webinterface des ESXi Host einloggen und dann unter Host => "VM erstellen/registrieren" die Punkt "Eine virtuelle Maschine aus einer OVF/OVA Datei importieren" auswählen: ![](images/ova/esxi/esxi-schritt1.png)
3. **OVA Datei importieren/auswählen:** Dann unter "2." einen Namen für die virtuelle Maschine vergeben sowie die *.ova Datei im blauen Feld zum Import vormerken: ![](images/ova/esxi/esxi-schritt2.png)
4. **Speicherort auswählen:** Danach dann unter "3." den Speicherort der neuen VM auswählen: ![](images/ova/esxi/esxi-schritt3.png)
5. **Bereitstellungsoptionen anpassen:** Dann unter "4." "Automatisch einschalten" deaktivieren: ![](images/ova/esxi/esxi-schritt4.png)
6. **Abschliessen der Konfiguration:** Dann unter "5." sicherstellen das die Konfiguration wie folgt übernommen wurde: ![](images/ova/esxi/esxi-schritt5.png)
7. **Konfiguration bearbeiten:** Dann nach dem Anlegen der virtuellen Maschine dort wieder auf "Bearbeiten" gehen und das gewünschte USB-Funkmodul unter "Anderes Gerät hinzufügen" hinzufügen und ggf. die gewünschte Festplattengröße eingeben: ![](images/ova/esxi/esxi-schritt6.png)
8. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.

#### Proxmox VE
<img src="images/ova/proxmox/proxmox-schritt0.png" width="250px" align="right">

Setzt man als Virtualisierungsumgebung die Software "Proxmox Virtual Environment (VE)" ein kann man mit folgender Anleitung eine Grundinstallation von RaspberryMatic vornehmen:


1. **Download:** Für Proxmox VE sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für Proxmox lediglich einmalig die `*.ova` Datei.
2. **.ova Datei in Proxmox Konsole kopieren:** Die `*.ova` Datei muss nun mittels SCP bzw. FTP in die Proxmox Konsole kopiert werden damit von dort aus im folgenden dann die `*.ova` Datei entsprechend importiert werden kann: ![](images/ova/proxmox/proxmox-schritt1.png)
3. **Proxmox Shell starten:** Nach einloggen in der Proxmox Weboberfläche kann man via Rechtsklick auf "pve" dann die "Shell" aufrufen um in die Kommandozeile von Proxmox zu gelangen: ![](images/ova/proxmox/proxmox-schritt2.png)
4. **.ova auspacken:** Da Proxmox nicht direkt `*.ova` Dateien verarbeiten kann muss man diese nun via the folgenden "tar" Befehls erst einmal auspacken: ![](images/ova/proxmox/proxmox-schritt3.png)
5. **.ovf Datei importieren:** Mit dem folgenden `importovf` Befehl kann man dann die `*.ovf` und die passende `*.vmdk` Datei automatisch als virtuelle Maschine importieren lassen (zu beachten gilt hierbei das man eine freie ID für die neue VM verwendet, d.h. in die Maschinenliste schauen und hier eine freie ID statt der "100" wählen): ![](images/ova/proxmox/proxmox-schritt4.png)
6. **Startvolume/disk vergrößern:** Danach sollte dann die neue RaspberryMatic VM im Proxmox Webinterface aufgetaucht sein und man kann nun in die "Hardware" Einstellungen auf das angelegte "Laufwerk" klicken und dort dann "Resize Disk" zum vergrößern der Festplatte drücken und dann im folgenden Dialog die gewünschte Größe der Festplatte eingeben: ![](images/ova/proxmox/proxmox-schritt5.png)
7. **USB-Gerät hinzufügen:** Um nun das USB Funkmodul hinzuzufügen geht man wiederum unter "Hardware" auf "Hinzufügen" und fügt dort das gewünschte USB Gerät hinzu das am Proxmox Host dann entsprechend verbunden sein muss: ![](images/ova/proxmox/proxmox-schritt6.png)
8. **Netzwerkkarte hinzufügen:** Nun muss noch eine kompatible Netzwerkkarte wie folgt hinzugefügt werden. Hierbei beachten als Netzwerkkartenmodell "VirtIO" auszuwählen: ![](images/ova/proxmox/proxmox-schritt7.png)
9. **Einstellungen kontrollieren:** Danach sollten dann die Einstellungen wie folgt aussehen: ![](images/ova/proxmox/proxmox-schritt8.png)
10. **Guest Agent aktivieren:** Damit der in RaspberryMatic installierte Guest Agent korrekt erkannt wird sollte unter "Optionen" noch der "Qemu Agent" wie folgt aktiviert werden: ![](images/ova/proxmox/proxmox-schritt9.png)
11. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.

#### Oracle VirtualBox
<img src="images/ova/virtualbox/vbox-schritt0.png" width="250px" align="right">

Beim Einsatz von "VirtualBox" als Virtualisierungsumgebung kann man anhand folgender Schritt-für-Schritt Anleitung eine Grundinstallation von RaspberryMatic vornehmen:


1. **Download:** Für VirtualBox sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für VirtualBox lediglich einmalig die `*.ova` Datei.
2. **Appliance importieren:** Hierzu in die graphische Oberfläche von VirtualBox gehen und dann mittels "Appliance importieren" eine frische/neue virtuelle Maschine anlegen: ![](images/ova/virtualbox/vbox-schritt1.png)
3. **Einstellungen kontrollieren:** Dann sollte sich folgender Dialog öffnen den man kontrollieren und/oder entsprechend anpassen kann: ![](images/ova/virtualbox/vbox-schritt2.png)
4. **Festplatte auf Wunschgröße vergrößern:** Nach drücken auf "Importieren" sollte man dann in den "Manager für virtuelle Medien" wechseln: ![](images/ova/virtualbox/vbox-schritt3.png)
5. **Festplatte vergrößern:** In dem Dialog sollte man dann auf die `RaspberryMatic.vdi` Datei mittels "Eigenschaften" gehen und dort mit dem Schieberegler die Festplattengröße auf seine Wunschgröße vergrößern (z.B. 64GB): ![](images/ova/virtualbox/vbox-schritt4.png)
6. **VM Einstellungen anpassen:** Danach muss noch kurz bei der VM auf "Bearbeiten" gegangen werden und einfach die Einstellungen mit "OK" wieder übernommen werden damit er gewisse Grundeinstellungen vornimmt und danach die VM dann korrekt starten kann: ![](images/ova/virtualbox/vbox-schritt5.png)
7. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.

#### Synology VMM
<img src="images/ova/synology/synology-schritt0.png" width="250px" align="right">

Besitzt man bereits ein von der Firma "Synology" vertriebenes sogenanntes "Diskstation" NAS/RAID System und erlaubt dieses die Installation des Zusatzpaketes "Synology Virtual Machine Manager (VMM)" dann kann man mit folgender Schritt-für-Schritt Anleitung eine Grundinstallation eines virtuellen RaspberryMatic Systemes vornehmen:


1. **Download:** Für "Synology VMM" sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für _Synology VMM_ lediglich einmalig die `*.ova` Datei.
2. **Virtuelle Maschine importieren:** Hierzu in die Weboberfläche des _Virtual Machine Manager_ gehen und dann mittels "Virtuelle Maschine" -> "Importieren" eine frische/neue virtuelle Maschine anlegen: ![](images/ova/synology/synology-schritt1.png)
3. **OVA Importformat auswählen:** Zum Importieren im folgenden Dialog das "OVA" Format auswählen: ![](images/ova/synology/synology-schritt2.png)
4. **Importmethode auswählen:** Im folgenden Dialog "Eine Datei vom PC hochladen" auswählen und dann mit "Durchsuchen" die vorher heruntergeladene `*.ova` Datei auswählen: ![](images/ova/synology/synology-schritt3.png)
5. **Speicherort auswählen:** Dann den Speicherort der neuen virtuellen Maschine auswählen: ![](images/ova/synology/synology-schritt4.png)
6. **Konfiguration kontrollieren:** Im darauf folgenden Dialog die importierte Konfiguration kontrollieren und ggf. an die eigenen Wünsche anpassen: ![](images/ova/synology/synology-schritt5.png)
7. **Virtuelle Festplattengröße einstellen:** Im folgenden Dialog dann die gewünschte initiale Größe der virtuellen Festplatte einstellen (64GB ist Standard, Minumum sollte 4GB sein) und den Haken unten aktivieren: ![](images/ova/synology/synology-schritt6.png)
8. **Festplattencontroller wählen:** Danach klickt man im selben Dialog auf das Einstellungsymbol (Rad) und stellt als Festplattencontrollertyp `VirtIO SCSI-Controller` wie folgt ein: ![](images/ova/synology/synology-schritt6.1.png)
9. **Netzwerkinterface konfigurieren:** Im darauf folgenden Dialog sollte man erneut auf das Einstellungssymbol (Rad) klicken um das "Modell" des Netzwerkinterfaces auf `virtio` abzuändern: ![](images/ova/synology/synology-schritt6.2.png)
10. **USB Controller hinzufügen:** Danach dann unter "andere Einstellungen" noch sicherstellen, das ein USB Controller hinzugefügt ist: ![](images/ova/synology/synology-schritt7.png)
11. **USB Funkmodul hinzufügen:** Nach dem Hinzufügen des USB Controllers dann in den Einstellungen das jeweilige USB Funkmodul (z.B. ein `HB-RF-USB`) wie folgt hinzufügen: ![](images/ova/synology/synology-schritt8.png)
12. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.

#### QNAP VirtualizationStation
<img src="images/ova/qnap/qnap-schritt0.png" width="250px" align="right">

Besitzt man ein von der Firma "QNAP" vertriebenes NAS/RAID System und erlaubt dieses die Installation des Zusatzpaketes "VirtualizationStation" dann kann man mit folgender Schritt-für-Schritt Anleitung eine Grundinstallation eines virtuellen RaspberryMatic Systemes vornehmen:

1. **Download:** Für ein QNAP NAS System sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für _QNAP VirtualizationStation_ lediglich einmalig die `*.ova` Datei.
2. **Virtuelle Maschine importieren:** Hierzu in das Webinterface der QNAP einloggen, VirtualizationStation öffnen und dann rechts oben "VM importieren": ![](images/ova/qnap/qnap-schritt1.png)
3. **Importmethode auswählen:** Im folgenden Dialog "Eine Datei vom PC hochladen" auswählen und dann mit "Durchsuchen" die vorher heruntergeladene *.ova Datei auswählen: ![](images/ova/qnap/qnap-schritt2.png)
4. **Speicherort auswählen:** Dann im nächsten Schritt den Speicherort der neuen virtuellen Maschine auswählen: ![](images/ova/qnap/qnap-schritt3.png)
5. **Autostart deaktivieren:** Im selben Dialog dann "Erweiterte Einstellungen" klicken um den automatischen Start nach einem Import zu deaktivieren (es müssen vor einem ersten Start noch Anpassungen im Folgenden vorgenommen werden): ![](images/ova/qnap/qnap-schritt4.png)
6. **Import starten:** Danach kann der Import gestartet werden und im Hauptinterface gewartet werden bis dieser abgeschlossen ist: ![](images/ova/qnap/qnap-schritt5.png)
7. **Virtuelle Festplattengröße einstellen:** Bevor die _RaspberryMatic VM_ nun das erste mal gestartet werden kann muss man erst noch die initiale Festplattengröße wie folgt anpassen/ändern: ![](images/ova/qnap/qnap-schritt6.png)
8. **USB Konfiguration:** Danach noch unter Einstellungen "USB => Gerät verbinden" auswählen: ![](images/ova/qnap/qnap-schritt7.png)
9. **USB Funkmodul hinzufügen:** Im darauffolgenden Dialog dann das jeweilige USB Funkmodul auswählen und somit der virtuellen Maschine zuweisen: ![](images/ova/qnap/qnap-schritt8.png)
10. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.

