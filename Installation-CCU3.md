<img src="images/ccu3/ccu3-schritt0.png" width="250px" align="right">

Um OpenCCU auf der von eQ-3/ELV vertriebenen [CCU3-Kompletthardware](https://de.elv.com/smart-home-zentrale-ccu3-inklusive-aio-creator-neo-lizenz-ccu-plugin-151965) in Betrieb zu nehmen, gehen Sie wie folgt vor. Die CCU3 basiert technisch auf einem Raspberry Pi 3 mit `RPI-RF-MOD`-Funkmodul, sodass OpenCCU direkt als Firmware-Upgrade eingespielt werden kann – inklusive Übernahme der bestehenden Konfiguration.

## Voraussetzungen

* Eine CCU3 mit **aktueller originaler CCU3-Firmware**. Die **Grundversion** (3.x.y) der aktuell genutzten CCU3-Firmware muss **kleiner oder gleich** der OpenCCU-Version (3.x.y.YYYYMMDD) sein, auf die umgestellt werden soll. Andernfalls kann es passieren, dass sich das erstellte **CCU3-Backup** unter OpenCCU **nicht** einspielen lässt. Daher die CCU3 vor der Umstellung zuerst auf die jeweils **aktuellste CCU3-Firmware** aktualisieren.
* Die Wahl der [Release-Variante](Einleitung#release-varianten): reguläres **OpenCCU** (ca. monatliche Updates) oder **OpenCCU-LTS** (2–3 Updates pro Jahr mit konservativeren Änderungen).

## Installation

1. **In die CCU3 einloggen**: Melden Sie sich in der **WebUI** der CCU3 an.
   ![](images/ccu3/ccu3-schritt1.png)
2. **System-Backup erstellen**: Führen Sie ein **aktuelles System-Backup** Ihrer CCU3 durch. In der WebUI unter `Einstellungen → Systemsteuerung → Sicherheit` auf **„Backup erstellen“** klicken und warten, bis die `*.sbk`-Datei heruntergeladen wurde.
   ![](images/ccu3/ccu3-schritt2.png)
3. **Aktuelle OpenCCU-Version herunterladen**: Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die aktuelle OpenCCU-Version als Archiv **`OpenCCU-3.x.y.YYYYMMDD-ccu3.tgz`** herunterladen – bzw. für OpenCCU-LTS unter **[OpenCCU-LTS Releases](https://github.com/homematicip/OpenCCU-LTS/releases/latest)** das Archiv **`OpenCCU-LTS-3.x.y.YYYYMMDD-ccu3.tgz`**.
   ![](images/ccu3/ccu3-schritt3.gif)
4. **OpenCCU-Upgrade hochladen**: In der WebUI unter `Einstellungen → Systemsteuerung → Zentralen-Wartung` die heruntergeladene **`*.tgz`-Datei** wie ein **normales Firmware-Update** über **„Datei auswählen / Choose File“** auswählen und anschließend über **„Hochladen / Upload“** übertragen. **Hinweis:** Das Archiv **nicht entpacken**.
   ![](images/ccu3/ccu3-schritt4.png)
5. **Lizenzbedingungen akzeptieren**: Nach dem Upload die angezeigten **Lizenzbedingungen (EULA)** akzeptieren und das Upgrade bestätigen.
   ![](images/ccu3/ccu3-schritt5.png)
6. **Firmware-Update abwarten**: Die CCU3 startet automatisch neu und signalisiert das laufende Upgrade durch eine **blinkende magentafarbene LED**. **Warnung:** Während dieser Phase die CCU3 **nicht** stromlos machen und den Vorgang **vollständig abwarten**! Je nach System kann dies **von wenigen Minuten bis zu einer Stunde** dauern.
7. **CCU3 startet in OpenCCU**: Danach startet die CCU3 erneut; die **gelbe LED** leuchtet und zeigt das **normale Hochfahren** an (siehe [Status-LED-Funktion](Administration#rpi-rf-mod--led-statuscodes)).
8. **In die OpenCCU-WebUI einloggen**: Verwenden Sie Ihren Webbrowser, um sich erneut mit der WebUI zu verbinden. Links oben sollte nun das **OpenCCU-Logo** sichtbar sein – dies bestätigt die erfolgreiche Installation. Die bisherige Konfiguration inklusive installierter CCU-Add-ons wurde dabei automatisch übernommen.
   ![](images/ccu3/ccu3-schritt8.png)

Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Das `*-ccu3.tgz`-Archiv wird **nur für den erstmaligen Umstieg** von der originalen CCU3-Firmware benötigt. Alle späteren Updates erfolgen wie gewohnt über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-rpi3.zip`-Archiv (für OpenCCU-LTS: `OpenCCU-LTS-*-rpi3.zip`).

## Deinstallation

Sollten Sie wieder auf die **offizielle CCU3-Firmware** zurückkehren wollen, folgen Sie bitte dem Abschnitt **[Deinstallation](Deinstallation#ccu3-hardware)**.
