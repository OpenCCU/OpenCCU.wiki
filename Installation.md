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

### CCU3

Um RaspberryMatic auf der von eQ3/ELV vertriebenen "CCU3" Kompletthardware in Betrieb zu nehmen muss wie folgt vorgegangen werden:

1. In die WebUI der bereits gestarteten CCU3 einloggen.
2. Sicherstellen das man vor dem Upgrade auf RaspberryMatic ein entsprechendes Konfigurationsbackup durchgeführt hat. Dazu sollte man in der WebUI unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` mittels Klick auf "Backup erstellen" ein entsprechende Backup erstellt und automatisch als `*.sbk` Datei heruntergeladen haben.
2. Danach unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste RaspberryMatic Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz` Archiv für die CCU3 herunterladen.
3. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein standardmäßiges Firmware-Update unter `Choose File` auswählen und dann das Update via `Hochladen` starten.
4. Nach dem Upload der `*.tgz` Datei sollte man die darauffolgenden Lizenzbedingungen akzeptieren und das Upgrade erneut quittieren.
5. Danach sollte die CCU3 automatisch neu starten und mittels Blinken der magentafarbigen LED anzeigen das das Upgrade eingespielt wird.
6. Danach startet die CCU3 dann automatisch erneut und die gelbe LED blinkt wieder zum signalisieren des normalen Hochfahrens der CCU3.
7. Danach kann dann wie vorher der bereits eingesetzt Webbrowser dazu verwendet werden sich mit der WebUI zu verbinden. Man sollte dann jedoch links oben ein RaspberryMatic Logo wiederfinden welches darauf hindeutet, dass es korrekt installiert wurde.

### ELV-Charly

Setzt man das von ELV vertriebene CCU-Selbstbauset – bestehend aus einem RaspberryPi3 + Funkmodul + Gehäuse – ein, muss man für die initiale Installation von RaspberryMatic wie folgt vorgehen:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die RaspberryPi3 Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-rpi3.zip` Archiv herunterladen.
2. Das Archiv mittels geeigneter Archivierungstools entpacken bzw. mit einem Doppelklick auf das Archiv alle darin beinhalteten Dateien extrahieren lassen.
3. Die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "Etcher" auf die mitgelieferte microSD-Karte flashen/kopieren lassen.
4. Die microSD-Karte in den RaspberryPi vorgesehenen microSD Kartenslot schieben.
5. Nach zusammenlöten des Funkmodules (RPI-RF-MOD) dieses auf den GPIO Bus des RaspberryPi stecken und das Gehäuse schließen.
6. Danach das dafür vorgesehenen Hohlsteckernetzteil an den Stromanschluss des Funkmodules anschliessen und und mit dem Stromnetz verbinden.
7. Danach startet der ELV-Charly dann automatisch und die gelbe LED blinkt zum signalisieren des normalen Hochfahrens.
8. Sobald die LED oben auf dem Gehäuse konstant blau leuchtet und die grüne LED an der Stirnseite des Gehäuses in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
9. Nun kann mittels Eingabe der Zeichenkette – https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden.

### RaspberryPi

Möchte man eigene RaspberryPi-basierte Hardware für den Betrieb von RaspberryMatic einsetzen, so kann man die grundsätzliche Installation und Betrieb wie folgt vornehmen:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die eingesetzte RaspberryPi-Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-rpiZ.zip` Archiv herunterladen. Hierbei beachten, das es für die verschiedene RaspberryPi Hardware-Generationen auch verschiedene Download-Archive gibt die genutzt werden müssen.
2. Das Archiv mittels geeigneter Archivierungstools entpacken bzw. mit einem Doppelklick auf das Archiv alle darin beinhalteten Dateien extrahieren lassen.
3. Die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "Etcher" auf eine freie microSD-Karte flashen/kopieren lassen.
4. Die microSD-Karte in den RaspberryPi vorgesehenen microSD Kartenslot schieben.
5. Nach zusammenlöten eines geeigneten Funkmodules dieses auf den GPIO Bus des RaspberryPi stecken bzw. via USB anschliessen und das Gehäuse schließen.
6. Danach das dafür vorgesehenen Steckernetzteil an den Stromanschluss des Funkmodules bzw. den RaspberryPi anschliessen und mit dem Stromnetz verbinden.
7. Danach startet der RaspberryPi dann automatisch und die rote LED des RaspberryPi sollte in regelmäßigen Abständen blinken um das Hochfahren zu signalisieren.
8. Sobald die gründe LED an der Stirnseite des RaspberryPi in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
9. Nun kann mittels Eingabe der Zeichenkette – https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden.

### Tinkerboard

Bei Einsatz eines ASUS Tinkerboard als Hardwareplattform für RaspberryMatic existiert die Möglichkeit entweder das ursprüngliche "ASUS Tinkerboard" Modell oder das aktuellere, mit einer eMMC vertriebene, "ASUS Tinkerboard S" einzusetzen. Die Grundinstallation unterscheidet sich hierbei nur in ein paar wenigen Punkten und kann wie folgt erfolgen:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die eingesetzte Tinkerboard-Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-tinkerboard.zip` Archiv herunterladen.
2. Das Archiv mittels geeigneter Archivierungstools entpacken bzw. mit einem Doppelklick auf das Archiv alle darin beinhalteten Dateien extrahieren lassen.
3. Bei Einsatz eines "Tinkerboard S" Modells (mit integrierter eMMC) kann man nun das Tinkerboard S via microUSB -> USB Adapter an den verwendeten Rechner anschliessen auf dem sich das ausgepackte Archiv befindet.
4. Nun die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "Etcher" auf eine freie microSD-Karte bzw. auf die interne eMMC flashen/kopieren lassen.
5. Ggf. die microSD-Karte in das Tinkerboard schieben (nicht für "Tinkerboard S" notwendig).
6. Nach zusammenlöten eines geeigneten Funkmodules dieses auf den GPIO Bus des Tinkerboard stecken bzw. via USB anschliessen und das Gehäuse schließen.
7. Danach das dafür vorgesehenen Steckernetzteil an den Stromanschluss des Funkmodules bzw. das Tinkerboard anschliessen und mit dem Stromnetz verbinden.
8. Dann startet das Tinkerboard automatisch und die rote LED des Boards sollte in regelmäßigen Abständen blinken um das Hochfahren zu signalisieren.
9. Sobald die grüne LED an der Stirnseite des Tinkerboard in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
10. Nun kann mittels Eingabe der Zeichenkette – https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden.

### Intel NUC

Möchte man RaspberryMatic auf performanter x86 Hardware einsetzen und hat ggf. für den Betrieb noch ein "intel NUC" System übrig, dann kann man mit der folgenden Anleitung dieses direkt auf einer internen SSD bzw. Festplatte wie folgt installieren:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die intelNUC-Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-intelnuc.zip` Archiv herunterladen.
2. **Die .zip-Datei entpacken:** Im Folgenden sollte man die `*.zip` Datei dann entsprechend entpacken damit man eine `*.img` Datei erhält die man dann im Folgenden nutzt.
3. **.img Datei via "Etcher" auf USB Stick flashen:** Danach sollte man dann mittels eines Imaging/Flash-Tools wie "Etcher" (https://www.balena.io/etcher/) die `*.img` Datei auf einen temporären USB-Stick (Mindestgröße 2GB) flashen/kopieren lassen.
4. **Von USB-Stick boot:** Nach Anschliessen des USB Sticks sollte man nach dem Anschalten des intelNUC die F10 Taste gedrückt halten und dort dann auszuwählen das man vom angeschlossenen USB-Stick direkt booten möchte.
6. **Via WebUI in CCU-Recovery System umbooten:** Wenn im Folgenden dann der intelNUC erfolgreich hochgefahren ist und man die WebUI über die am Monitor angezeigte IP-Adresse erreichen kann sollte man unmittelbar in das CCU-Recovery System umbooten (`Einstellungen -> Zentralen-Wartung -> Neustart im Recovery Modus`).
7. **System clonen:** Sobald das System dann in den CCU-Recovery Modus gewechselt hat sollte man sich mit dem Webbrowser mit der Recovery-WebUI verbinden (http://homematic-raspi/) und dort dann `Clone System `auswählen:
8. **Zielgerät auswählen:** Im Untermenü sollte man dann in der dort angezeigten Drop-Down-Liste alle zusätzlich angeschlossenen (internen) Geräte angezeigt bekommen auf die man das aktuell auf dem USB Stick befindliche System clonen lassen kann. Hier sollte man also das Zielgerät entsprechend auswählen:
9. **Kopiervorgang durchführen:** Nach starten des Cloning-Prozesses sollte man warten bis dieser wie folgt abgeschlossen ist:
10. **Das erste mal starten:** Nach Beendigung des Kopiervorganges sollte man dann den intelNUC abschalten, den USB-Stick herausziehen und dann nur mit dem angeschlossenen (ggf. internen) Zielgerät starten. Danach sollte dann x86-RaspberryMatic hoffentlich wie gewohnt hochfahren und wenn man ein USB angeschlossenes Funkmodul (ggf. via HB-RF-USB) auch bereits angeschlossen hat sollte auch dieses korrekt funktionieren und die WebUI nach dem Startvorgang unter http://homematic-raspi/) für die weitere Konfiguration erreichbar sein.

## Grundinstallation (Virtuell)

Zusätzlich zu den Installationen auf echter Hardware gibt es auch die Möglichkeit RaspberryMatic in modernen Virtualisierungsumgebungen wie vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc. als virtuelle x86 Maschine zu installieren und zusammen mit einem passenden USB-basierten HomeMatic Funkmodul zu verwenden. Hierbei wird RaspberryMatic als sogenanntes `*.ova` Archiv herausgebracht das man in die gängigen Virtualisierungslösung mit wenigen Klick direkt importieren lassen kann. Dies soll im Folgenden für jede unterstützte Virtualisierungsplattform separat beschrieben werden:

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

