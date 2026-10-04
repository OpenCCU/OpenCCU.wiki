Bei Verwendung eines Einplatinencomputers der **ODROID**-Serie von Hardkernel als Hardwareplattform für **OpenCCU** erfolgt die Grundinstallation wie folgt.

## Voraussetzungen

* Ein unterstütztes **ODROID-Modell** mit passendem OpenCCU-Image:

  | ODROID-Modell | Image |
  | ------------- | ----- |
  | ODROID-N2, ODROID-N2+ | `odroid-n2` |
  | ODROID-C4 | `odroid-c4` |
  | ODROID-C2 | `odroid-c2` |

* Eine **microSD-Karte** oder ein **eMMC-Modul** mit mindestens **8 GB**.
* Ein [unterstütztes Funkmodul](Einleitung#voraussetzungen): Das `RPI-RF-MOD` bzw. `HM-MOD-RPI-PCB` kann direkt auf den GPIO-Header des ODROID gesteckt werden; alternativ können USB-Funkmodule (z. B. `HmIP-RFUSB`, `HB-RF-USB-2`) oder ein `HB-RF-ETH` verwendet werden.
* Ein Rechner mit Kartenleser (bzw. eMMC-Adapter) und einem Imaging-Tool, z. B. dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

## Installation

1. **Release herunterladen**
   Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die zum eingesetzten Modell passende Datei **`OpenCCU-X.XX.XX.YYYYMMDD-odroid-n2.zip`**, **`…-odroid-c4.zip`** bzw. **`…-odroid-c2.zip`** herunterladen.

2. **ZIP entpacken**
   Das Archiv mit einem geeigneten Tool entpacken; danach steht eine **`*.img`**-Datei bereit.

3. **Image schreiben**
   Die **`*.img`** mit einem Imaging-Tool (z. B. Raspberry Pi Imager über „Eigenes Image“) auf die **microSD-Karte** bzw. das per Adapter angeschlossene **eMMC-Modul** schreiben (alle Daten werden gelöscht).

4. **Speichermedium einsetzen**
   Die microSD-Karte bzw. das eMMC-Modul in den ODROID einsetzen. Beim **ODROID-N2/N2+** muss der **Boot-Schalter** dabei auf **„MMC“** stehen.

5. **Funkmodul anschließen**
   Entweder das **`RPI-RF-MOD`** (bzw. `HM-MOD-RPI-PCB`) **auf den GPIO-Header** stecken **oder** ein **USB-Funkmodul** verbinden.

6. **In Betrieb nehmen**
   Den ODROID per **Ethernet-Kabel** mit dem lokalen Netzwerk verbinden und die **Stromversorgung** anschließen.

7. **Startvorgang beobachten**
   Der ODROID startet automatisch. Die blaue **Status-LED** signalisiert den Bootvorgang und pulsiert nach erfolgreichem Start im **Heartbeat-Modus** (siehe [Status-LED-Funktion](Administration#status-led-funktion)). Der **erste Start** kann **etwas länger** dauern. Ist kein Monitor angeschlossen, werden die HDMI-Ausgänge zur Vermeidung von Funkstörungen automatisch abgeschaltet.

8. **Mit der WebUI verbinden**
   Im Browser **`http://openccu/`** aufrufen (alternativ die per DHCP vergebene IP-Adresse verwenden), um die **OpenCCU-WebUI** zu öffnen. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem passenden `*-odroid-n2.zip`, `*-odroid-c4.zip` oder `*-odroid-c2.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
