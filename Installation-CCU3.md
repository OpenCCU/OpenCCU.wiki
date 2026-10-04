<img src="images/ccu3/ccu3-schritt0.png" width="250px" align="right">

Um OpenCCU auf der von eQ-3/ELV vertriebenen [CCU3-Kompletthardware](https://de.elv.com/smart-home-zentrale-ccu3-inklusive-aio-creator-neo-lizenz-ccu-plugin-151965) in Betrieb zu nehmen, gehen Sie wie folgt vor.

***Bitte beachten:***

Vor der Installation auf einer CCU3 muss sichergestellt sein, **dass** zur Zeit der Umstellung die **Grundversion** (3.x.y) der aktuell genutzten **originalen CCU3-Firmware** **kleiner oder gleich** der OpenCCU-Version (3.x.y.YYYYMMDD) ist, auf die umgestellt werden soll. Andernfalls kann es passieren, dass sich das erstellte **CCU3-Backup** unter OpenCCU **nicht** einspielen lässt. Stellen Sie daher sicher, dass Sie die **CCU3 vor der Umstellung** zuerst auf die jeweils **aktuellste CCU3-Firmware** aktualisiert haben.

## Installation

1. **In die CCU3 einloggen**: Melden Sie sich in der **WebUI** der CCU3 an.  
   ![](images/ccu3/ccu3-schritt1.png)
2. **System-Backup erstellen**: Führen Sie ein **aktuelles System-Backup** Ihrer CCU3 durch. In der WebUI unter `Einstellungen → Systemsteuerung → Sicherheit` auf **„Backup erstellen“** klicken und warten, bis die `*.sbk`-Datei heruntergeladen wurde.  
   ![](images/ccu3/ccu3-schritt2.png)
3. **Aktuelle OpenCCU-Version herunterladen**: Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die zur aktuellen CCU3-Version passende OpenCCU-Version als Archiv **`OpenCCU-3.x.y.YYYYMMDD-ccu3.tgz`** herunterladen.  
   ![](images/ccu3/ccu3-schritt3.gif)
4. **OpenCCU-Upgrade hochladen**: In der WebUI unter `Einstellungen → Systemsteuerung → Zentralen-Wartung` die heruntergeladene **`*.tgz`-Datei** wie ein **normales Firmware-Update** über **„Datei auswählen / Choose File“** auswählen und anschließend über **„Hochladen / Upload“** übertragen. **Hinweis:** Das Archiv **nicht entpacken**.  
   ![](images/ccu3/ccu3-schritt4.png)
5. **Lizenzbedingungen akzeptieren**: Nach dem Upload die angezeigten **Lizenzbedingungen (EULA)** akzeptieren und das Upgrade bestätigen.  
   ![](images/ccu3/ccu3-schritt5.png)
6. **Firmware-Update abwarten**: Die CCU3 startet automatisch neu und signalisiert das laufende Upgrade durch **blinkende magentafarbene LED**. **Warnung:** Während dieser Phase die CCU3 **nicht** stromlos machen und den Vorgang **vollständig abwarten**! Je nach System kann dies **von wenigen Minuten bis zu einer Stunde** dauern.
7. **CCU3 startet in OpenCCU**: Danach startet die CCU3 erneut; die **gelbe LED** blinkt und zeigt das **normale Hochfahren** an.
8. **In die OpenCCU-WebUI einloggen**: Verwenden Sie Ihren Webbrowser, um sich erneut mit der WebUI zu verbinden. Links oben sollte nun das **OpenCCU-Logo** sichtbar sein – dies bestätigt die erfolgreiche Installation.  
   ![](images/ccu3/ccu3-schritt8.png)

## Deinstallation

Sollten Sie wieder auf die **offizielle CCU3-Firmware** zurückkehren wollen, folgen Sie bitte dem Abschnitt **[Deinstallation](Deinstallation#ccu3-hardware)**.
