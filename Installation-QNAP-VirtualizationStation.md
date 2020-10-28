<img src="images/ova/qnap/qnap-schritt0.png" width="250px" align="right">

Besitzt man ein von der Firma "QNAP" vertriebenes NAS/RAID System und erlaubt dieses die Installation des Zusatzpaketes "VirtualizationStation" dann kann man mit folgender Schritt-für-Schritt Anleitung eine Grundinstallation eines virtuellen RaspberryMatic Systemes vornehmen:

1. **Download:** Für ein QNAP NAS System sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man für _QNAP VirtualizationStation_ lediglich einmalig die `*.ova` Datei.
2. **Virtuelle Maschine importieren:** Hierzu in das Webinterface der QNAP einloggen, VirtualizationStation öffnen und dann rechts oben "VM importieren":

   ![](images/ova/qnap/qnap-schritt1.png)
3. **Importmethode auswählen:** Im folgenden Dialog "Eine Datei vom PC hochladen" auswählen und dann mit "Durchsuchen" die vorher heruntergeladene *.ova Datei auswählen: ![](images/ova/qnap/qnap-schritt2.png)
4. **Speicherort auswählen:** Dann im nächsten Schritt den Speicherort der neuen virtuellen Maschine auswählen: ![](images/ova/qnap/qnap-schritt3.png)
5. **Autostart deaktivieren:** Im selben Dialog dann "Erweiterte Einstellungen" klicken um den automatischen Start nach einem Import zu deaktivieren (es müssen vor einem ersten Start noch Anpassungen im Folgenden vorgenommen werden): ![](images/ova/qnap/qnap-schritt4.png)
6. **Import starten:** Danach kann der Import gestartet werden und im Hauptinterface gewartet werden bis dieser abgeschlossen ist:

   ![](images/ova/qnap/qnap-schritt5.png)
7. **Virtuelle Festplattengröße einstellen:** Bevor die _RaspberryMatic VM_ nun das erste mal gestartet werden kann muss man erst noch die initiale Festplattengröße wie folgt anpassen/ändern: ![](images/ova/qnap/qnap-schritt6.png)
8. **Grafikausgabe einstellen:** Zusätzlich zur Festplattengröße muss danach noch unter dem Punkt "Video" sichergestellt werden das dort als Grafikausgabegerät "VMVGA" angegeben ist damit die Konsolenausgabe danach korrekt funktioniert.
9. **USB Konfiguration:** Danach noch unter Einstellungen "USB => Gerät verbinden" auswählen: ![](images/ova/qnap/qnap-schritt7.png)
10. **USB Funkmodul hinzufügen:** Im darauffolgenden Dialog dann das jeweilige USB Funkmodul auswählen und somit der virtuellen Maschine zuweisen:

   ![](images/ova/qnap/qnap-schritt8.png)

11. **Das erste mal starten:** Nach diesen Aktionen sollte es nun möglich sein die virtuelle RaspberryMatic das erste mal zu starten um dann in der virtuellen Konsole/Bildschirm den normalen Bootvorgang zu sehen. Dies sollte dann hoffentlich dazu führen das sich die neue virtuelle CCU/RaspberryMatic dann mit Ihrer neuen IP-Adresse meldet und man ganz normal dann in einem Webbrowser zur WebUI der virtuellen RaspberryMatic gelangen sollte.