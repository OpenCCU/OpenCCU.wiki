Nachdem die notwendigen Hard- und Softwarevorraussetzungen für die Installation von _RaspberryMatic_ kontrolliert und entsprechend erfüllt wurden, kann man mittels der folgenden Abschnitte mit der eigentlichen Installation von RaspberryMatic fortfahren. Der Ablauf der Installation unterscheidet sich hierbei von der jeweilig eingesetzten Hardwareplattform, sodass in den folgenden Abschnitten die Installation für jede Hardwareplattform separat mittels Schritt-für-Schritt Anleitungen erklärt wird.

## Schnellstart

Für Ungeduldige bzw. für bereits fortgeschrittene CCU/HomeMatic/Linux Nutzer soll die folgende Schnellstart-Anleitung die prinzipiellen Schritte erklären die bei jeder Hardware-basierten Anleitung in ähnlichem Ablauf wiederzufinden sind um die RaspberryMatic Installation vorzunehmen:

**Bei Einsatz einer CCU3 Hardware:**
1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz` Archiv herunterladen.
2. In die WebUI der bereits gestarteten CCU3 einloggen.
3. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein normnales Firmware-Update unter `Choose File` auswählen und dann das Update via `Hochladen` starten.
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