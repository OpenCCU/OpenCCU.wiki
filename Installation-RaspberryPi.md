<img src="images/rpi/rpi-schritt0.png" width="250px" align="right">

Wenn du eigene **Raspberry-Pi**-basierte Hardware für den Betrieb von **OpenCCU** verwenden möchtest, kannst du die **Grundinstallation** wie folgt durchführen.

## Voraussetzungen

* Ein unterstütztes **Raspberry-Pi-Modell** mit passendem OpenCCU-Image:

  | Raspberry-Pi-Modell | Image |
  | ------------------- | ----- |
  | Raspberry Pi 5 | `rpi5` |
  | Raspberry Pi 4 Model B, Raspberry Pi 400, Compute Module 4 | `rpi4` |
  | Raspberry Pi 3 Model B/B+/A+, Compute Module 3, Raspberry Pi Zero 2 W | `rpi3` |

  Ältere Modelle (Raspberry Pi 1, Raspberry Pi Zero/Zero W, Raspberry Pi 2) werden seit Version 3.87.6.20260313 nicht mehr unterstützt; die letzte für diese Modelle verfügbare Version ist 3.85.7.20260131.
* Eine **microSD-Karte** (bzw. ein USB-Stick, eine USB-SSD oder beim Raspberry Pi 5 auch eine NVMe-SSD, siehe [USB-Boot](Experten-Features#usb-boot)) mit mindestens **8 GB**.
* Die Wahl der [Release-Variante](Einleitung#release-varianten): reguläres **OpenCCU** oder – für die mit dem Image `rpi3` betriebenen Modelle – **OpenCCU-LTS**. Für OpenCCU-LTS wird das Archiv `OpenCCU-LTS-*-rpi3.zip` von den [OpenCCU-LTS Releases](https://github.com/homematicip/OpenCCU-LTS/releases/latest) heruntergeladen und im Raspberry Pi Imager über „Eigenes Image“ ausgewählt.
* Ein passendes **Netzteil** – eine zu schwache Stromversorgung führt zu Instabilitäten und wird mit der Alarmmeldung `WatchDog: low-voltage` gemeldet.
* Ein [unterstütztes Funkmodul](Einleitung#voraussetzungen), z. B. `RPI-RF-MOD`, `HmIP-RFUSB` oder `HB-RF-USB-2`.
* Ein Rechner mit Kartenleser und dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

## Installation

1. **Raspberry Pi Imager installieren**
   Bevor OpenCCU auf eine **microSD-Karte** geschrieben werden kann, den aktuellen *Raspberry Pi Imager* für das verwendete Betriebssystem installieren:
   <https://www.raspberrypi.com/software/>
   ![](images/rpi/rpi-schritt1.png)

2. **Gerät auswählen**
   Nach dem Start des Imagers das verwendete **Raspberry-Pi-Modell** auswählen. Der Imager bietet anschließend nur noch die für dieses Modell passenden Images an.

3. **OpenCCU auswählen**
   Als Betriebssystem unter **„Other specific-purpose OS → Home assistants and home automation“** den Eintrag **„OpenCCU“** und anschließend das passende Image auswählen.
   ![](images/rpi/rpi-schritt2.png)
   ![](images/rpi/rpi-schritt3.png)

4. **Installationsmedium auswählen**
   Die **microSD-Karte** per Kartenleser mit dem Rechner verbinden und im Imager als Speichermedium auswählen.
   ![](images/rpi/rpi-schritt4.png)

5. **Image schreiben**
   Das ausgewählte Image auf die Karte schreiben (alle Daten auf der Karte werden gelöscht). Angebotene Anpassungen des Betriebssystems (Benutzer, WLAN, etc.) werden von OpenCCU nicht verwendet und können übersprungen werden.
   ![](images/rpi/rpi-schritt5.png)

6. **microSD-Karte einsetzen**
   Die vorbereitete Karte in den **microSD-Kartenslot** des Raspberry Pi einsetzen.

7. **Funkmodul anschließen**
   Je nach Hardware entweder das **`RPI-RF-MOD`** (oder `HM-MOD-RPI-PCB`) **auf den GPIO-Header** stecken **oder** ein **USB-Funkmodul** (z. B. **`HmIP-RFUSB`**, **`HB-RF-USB`/`-2`**) verbinden. Gehäuse anschließend schließen.

8. **In Betrieb nehmen**
   Den Raspberry Pi per **Ethernet-Kabel** mit dem lokalen Netzwerk verbinden und die **Stromversorgung** anschließen. Beim Raspberry Pi Zero 2 W, der keinen Ethernet-Anschluss besitzt, wird ein USB-Ethernet-Adapter benötigt oder die [WLAN-Verbindung](Experten-Features#wlanwifi-nutzung) vorab eingerichtet.

9. **Startvorgang beobachten**
   Der Raspberry Pi startet automatisch. Die **Status-LEDs** signalisieren den Bootvorgang (siehe [Status-LED-Funktion](Administration#status-led-funktion)); der **erste Start** kann **etwas länger** dauern.

10. **Startvorgang beendet**
    Sobald die grüne LED im **Heartbeat-Modus** pulsiert und der Raspberry Pi im Netzwerk erscheint, ist das System betriebsbereit.

11. **Mit der WebUI verbinden**
    Im Browser **`http://openccu/`** aufrufen (alternativ die per DHCP vergebene IP-Adresse verwenden), um die **OpenCCU-WebUI** zu öffnen. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

> [!NOTE]
> Beim **Raspberry Pi 4** können an den **USB-3-Ports** angeschlossene Geräte den Funkempfang eines GPIO-Funkmoduls stören (siehe [Bekannte Probleme](Support#1-geringe-sende-empfangsleistung-des-funkmoduls)).

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem passenden `*-rpi3.zip`, `*-rpi4.zip` oder `*-rpi5.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
