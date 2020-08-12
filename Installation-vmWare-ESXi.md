<img src="images/ova/esxi/esxi-schritt0.png" width="250px" align="right">

Setzt man als Virtualisierungsumgebung die Software "vmWare ESXi" ab Version 5.0 ein kann man mit folgender Anleitung eine Grundinstallation von RaspberryMatic in ESXi vornehmen:


1. **Download:** Für vmWare ESXi sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für ESXi lediglich einmalig die `*.ova` Datei.
2. **Anlegen einer neuen virtuellen Maschine unter ESXi:** Hierzu in das Webinterface des ESXi Host einloggen und dann unter Host => "VM erstellen/registrieren" die Punkt "Eine virtuelle Maschine aus einer OVF/OVA Datei importieren" auswählen: ![](images/ova/esxi/esxi-schritt1.png)
3. **OVA Datei importieren/auswählen:** Dann unter "2." einen Namen für die virtuelle Maschine vergeben sowie die *.ova Datei im blauen Feld zum Import vormerken: ![](images/ova/esxi/esxi-schritt2.png)
4. **Speicherort auswählen:** Danach dann unter "3." den Speicherort der neuen VM auswählen: ![](images/ova/esxi/esxi-schritt3.png)
5. **Bereitstellungsoptionen anpassen:** Dann unter "4." "Automatisch einschalten" deaktivieren: ![](images/ova/esxi/esxi-schritt4.png)
6. **Abschliessen der Konfiguration:** Dann unter "5." sicherstellen das die Konfiguration wie folgt übernommen wurde: ![](images/ova/esxi/esxi-schritt5.png)
7. **Konfiguration bearbeiten:** Dann nach dem Anlegen der virtuellen Maschine dort wieder auf "Bearbeiten" gehen und das gewünschte USB-Funkmodul unter "Anderes Gerät hinzufügen" hinzufügen und ggf. die gewünschte Festplattengröße eingeben:

   ![](images/ova/esxi/esxi-schritt6.png)
8. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.