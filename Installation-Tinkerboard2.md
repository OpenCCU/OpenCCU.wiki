Bei Verwendung eines **ASUS Tinker Board 2** bzw. **Tinker Board 2S** als Hardwareplattform für **OpenCCU** erfolgt die Grundinstallation wie folgt.

> [!NOTE]
> Das ursprüngliche **ASUS Tinker Board** bzw. **Tinker Board S** wird nicht mehr unterstützt (siehe [Tinker Board](Installation-Tinkerboard)).

## Voraussetzungen

* Ein **ASUS Tinker Board 2** oder **Tinker Board 2S**.
* Eine **microSD-Karte** mit mindestens **8 GB** – beim **Tinker Board 2S** alternativ das interne **eMMC** (siehe [Installation auf dem eMMC (Tinker Board 2S)](#installation-auf-dem-emmc-tinker-board-2s)).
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

## Installation auf dem eMMC (Tinker Board 2S)

Das **Tinker Board 2S** verfügt über einen internen **eMMC-Speicher**, auf den OpenCCU anstelle einer microSD-Karte installiert werden kann. Das eMMC wird dazu per **USB Type-C** als USB-Massenspeicher (UMS) an einem Rechner bereitgestellt und dort wie eine microSD-Karte beschrieben (siehe auch die ASUS-Anleitungen [How to Flash Tinker Board 2 OS](https://www.asus.com/support/faq/1055406/) und [How to Recover a Failed Flash of Tinker Board 2](https://www.asus.com/support/faq/1055407/)).

**Erstinstallation (Auslieferungszustand):**

1. Sicherstellen, dass **keine microSD-Karte** eingesetzt ist.
2. Das Tinker Board 2S per **USB-Type-C-Kabel** (mit Datenleitungen) mit dem Rechner verbinden und anschließend die **Stromversorgung** anschließen.
3. Das ab Werk installierte U-Boot startet automatisch im **UMS-Modus**; das eMMC erscheint am Rechner als Laufwerk.
4. Die entpackte **`*.img`** mit einem Imaging-Tool (z. B. Raspberry Pi Imager über „Eigenes Image“) auf dieses Laufwerk schreiben.
5. USB-Type-C-Kabel und Stromversorgung trennen und mit [Schritt 5 der Installation](#installation) fortfahren.

**Erneutes Beschreiben bzw. Wiederherstellung:**
Nach der Installation von OpenCCU befindet sich das U-Boot von OpenCCU auf dem eMMC; der UMS-Modus steht dann ggf. nicht mehr zur Verfügung. In diesem Fall:

1. Eine microSD-Karte mit einem **Tinker-Board-2S-Image von ASUS** vorbereiten und einsetzen.
2. Den Jumper **J3** von „Disabled“ auf **„MASKROM (Recovery)“** umsetzen.
3. Das Board per USB Type-C mit dem Rechner verbinden und die Stromversorgung anschließen; das eMMC erscheint wieder als Laufwerk und kann mit der OpenCCU-`*.img` beschrieben werden.
4. Anschließend Stromversorgung und USB-Kabel trennen, den Jumper **J3** wieder auf **„Disabled“** setzen und die microSD-Karte entfernen.

> [!NOTE]
> Eine eingesetzte **microSD-Karte** hat beim Start **Vorrang** vor dem eMMC. Für den Betrieb vom eMMC darf daher keine microSD-Karte eingesetzt sein.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-tinkerboard2.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
