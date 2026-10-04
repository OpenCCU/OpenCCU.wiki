<img src="images/elv/elv-schritt0.png" width="250px" align="right">

Setzt man den von ELV vertriebenen **„ELV-Charly“** CCU-Selbstbausatz – bestehend aus **Raspberry Pi 3**, **Funkmodul `RPI-RF-MOD`** und **Gehäuse** – ein, erfolgt die **Erstinstallation von OpenCCU** wie folgt.

## Voraussetzungen

* Ein vollständig aufgebauter ELV-Charly.
* Eine **microSD-Karte** mit mindestens **8 GB**. Die dem Bausatz ggf. beiliegende 4-GB-Karte reicht seit Version 3.87.6.20260509 nicht mehr aus.
* Ein Rechner mit Kartenleser und dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
* Die Wahl der [Release-Variante](Einleitung#release-varianten): reguläres **OpenCCU** oder **OpenCCU-LTS**. Für OpenCCU-LTS wird das Archiv `OpenCCU-LTS-*-rpi3.zip` von den [OpenCCU-LTS Releases](https://github.com/homematicip/OpenCCU-LTS/releases/latest) heruntergeladen und im Raspberry Pi Imager über „Eigenes Image“ ausgewählt.

## Installation

1. **Raspberry Pi Imager installieren**
   Bevor OpenCCU auf eine **microSD-Karte** geschrieben werden kann, den aktuellen *Raspberry Pi Imager* für das verwendete Betriebssystem installieren:
   <https://www.raspberrypi.com/software/>
   ![](images/rpi/rpi-schritt1.png)

2. **Gerät auswählen**
   Nach dem Start des Imagers als Gerät **„Raspberry Pi 3“** auswählen.

3. **OpenCCU auswählen**
   Als Betriebssystem unter **„Other specific-purpose OS → Home assistants and home automation“** den Eintrag **„OpenCCU“** und anschließend das zum **Raspberry Pi 3** passende Image auswählen.
   ![](images/rpi/rpi-schritt2.png)
   ![](images/rpi/rpi-schritt3.png)

4. **Installationsmedium auswählen**
   Die **microSD-Karte** per Kartenleser mit dem Rechner verbinden und im Imager als Speichermedium auswählen.
   ![](images/rpi/rpi-schritt4.png)

5. **Image schreiben**
   Das ausgewählte Image auf die Karte schreiben (alle Daten auf der Karte werden gelöscht). Angebotene Anpassungen des Betriebssystems (Benutzer, WLAN, etc.) werden von OpenCCU nicht verwendet und können übersprungen werden.
   ![](images/rpi/rpi-schritt5.png)

6. **microSD-Karte einsetzen**
   Die vorbereitete Karte in den für den ELV-Charly vorgesehenen microSD-Kartenslot einsetzen.

7. **Funkmodul montieren**
   Nach dem Zusammenlöten das Funkmodul **`RPI-RF-MOD`** auf den GPIO-Header stecken und das Gehäuse schließen.

8. **In Betrieb nehmen**
   Den ELV-Charly per **Netzwerkkabel** mit dem lokalen Netzwerk verbinden und das **Steckernetzteil** am Funkmodul anschließen.

9. **Startvorgang beobachten**
   Der ELV-Charly startet automatisch. Die **rote LED** an der Stirnseite sowie die **gelbe LED** auf der Oberseite blinken in regelmäßigen Abständen und signalisieren das Hochfahren. Der erste Start kann etwas länger dauern.

10. **Startvorgang beendet**
    Sobald die **grüne LED** an der Stirnseite in regelmäßiger Frequenz blinkt, ist das System ordnungsgemäß hochgefahren.

11. **Mit der WebUI verbinden**
    Im Browser **`http://openccu/`** aufrufen (alternativ die per DHCP vergebene IP-Adresse verwenden), um die **OpenCCU-WebUI** zu öffnen. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-rpi3.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
