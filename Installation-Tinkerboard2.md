Bei Verwendung eines **ASUS Tinker Board 2** bzw. **Tinker Board 2S** als Hardwareplattform für **OpenCCU** erfolgt die Grundinstallation wie folgt.

> [!NOTE]
> Das ursprüngliche **ASUS Tinker Board** bzw. **Tinker Board S** wird nicht mehr unterstützt (siehe [Tinker Board](Installation-Tinkerboard)).

## Voraussetzungen

* Ein **ASUS Tinker Board 2** oder **Tinker Board 2S**.
* Eine **microSD-Karte** mit mindestens **8 GB**.
* Ein [unterstütztes Funkmodul](Einleitung#voraussetzungen): Das `RPI-RF-MOD` bzw. `HM-MOD-RPI-PCB` kann direkt auf den GPIO-Header des Tinker Board 2 gesteckt werden; alternativ können USB-Funkmodule (z. B. `HmIP-RFUSB`, `HB-RF-USB-2`) oder ein `HB-RF-ETH` verwendet werden.
* Ein Rechner mit Kartenleser und einem Imaging-Tool, z. B. dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

## Installation

1. **Release herunterladen**
   Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die Datei **`OpenCCU-X.XX.XX.YYYYMMDD-tinkerboard2.zip`** herunterladen.

2. **ZIP entpacken**
   Das Archiv mit einem geeigneten Tool entpacken; danach steht eine **`*.img`**-Datei bereit.

3. **Image schreiben**
   Die **`*.img`** mit einem Imaging-Tool (z. B. Raspberry Pi Imager über „Eigenes Image“) auf die **microSD-Karte** schreiben (alle Daten werden gelöscht).

4. **microSD-Karte einsetzen**
   Die vorbereitete Karte in den microSD-Kartenslot des Tinker Board 2 einsetzen.

5. **Funkmodul anschließen**
   Entweder das **`RPI-RF-MOD`** (bzw. `HM-MOD-RPI-PCB`) **auf den GPIO-Header** stecken **oder** ein **USB-Funkmodul** verbinden.

6. **In Betrieb nehmen**
   Das Tinker Board 2 per **Ethernet-Kabel** mit dem lokalen Netzwerk verbinden und die **Stromversorgung** anschließen.

7. **Startvorgang beobachten**
   Das Board startet automatisch. Die **Status-LEDs** signalisieren den Bootvorgang (siehe [Status-LED-Funktion](Administration#status-led-funktion)); der **erste Start** kann **etwas länger** dauern.

8. **Mit der WebUI verbinden**
   Im Browser **`http://openccu/`** aufrufen (alternativ die per DHCP vergebene IP-Adresse verwenden), um die **OpenCCU-WebUI** zu öffnen. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-tinkerboard2.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
