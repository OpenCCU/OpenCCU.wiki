<img src="images/nuc/nuc-schritt0.png" width="250px" align="right">

Wenn du **OpenCCU** auf performanter Standard-Hardware betreiben möchtest – z. B. einem **Intel NUC** oder einem anderen **x86_64**-Mini-PC bzw. einem **ARM64 (aarch64)**-System mit UEFI-Firmware –, kannst du OpenCCU wie folgt **direkt auf einer internen SSD/Festplatte** installieren. Dafür stehen die beiden Images **Generic x86_64** und **Generic aarch64** zur Verfügung.

## Voraussetzungen

* Ein x86_64- bzw. ARM64-System mit **UEFI**-Firmware. Die Images booten **ausschließlich per UEFI** (kein Legacy-/BIOS-Boot); **Secure Boot** muss ggf. im UEFI-Setup deaktiviert werden.
* Ein interner Datenträger (SSD/Festplatte) mit mindestens **8 GB**, auf den OpenCCU installiert wird. **Alle Daten auf diesem Datenträger werden gelöscht.**
* Ein **temporärer USB-Stick** mit mindestens **4 GB** für die Installation.
* Ein [unterstütztes USB- bzw. netzwerkbasiertes Funkmodul](Einleitung#voraussetzungen), z. B. `HmIP-RFUSB`, `HB-RF-USB-2` (mit `RPI-RF-MOD`) oder `HB-RF-ETH`.
* Für die Erstinstallation ein angeschlossener **Monitor**, um die IP-Adresse ablesen zu können (alternativ die IP-Adresse im Router nachsehen).

> [!NOTE]
> Das Image **Generic aarch64** wird außerdem für virtuelle Maschinen auf ARM-basierten Hypervisoren verwendet, z. B. bei [Proxmox VE auf ARM](Installation-Proxmox-VE).

## Installation

1. **Release herunterladen**
   Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die passende Variante als Archiv herunterladen:
   * **`OpenCCU-X.XX.XX.YYYYMMDD-generic-x86_64.zip`** für x86_64-Systeme bzw.
   * **`OpenCCU-X.XX.XX.YYYYMMDD-generic-aarch64.zip`** für ARM64-Systeme.

2. **ZIP entpacken**
   Das `*.zip` entpacken, sodass eine **`*.img`**-Datei zur Verfügung steht.

3. **Image auf USB-Stick schreiben**
   Die `*.img` mit einem Imaging-Tool wie dem **[Raspberry Pi Imager](https://www.raspberrypi.com/software/)** (über „Eigenes Image“) auf den **temporären USB-Stick** schreiben.

4. **Vom USB-Stick booten**
   USB-Stick am System anstecken, beim Einschalten das **UEFI-Bootmenü** aufrufen (je nach Hersteller z. B. mit `F10`, `F12` oder `ESC`) und den USB-Stick auswählen.

5. **In den Recovery-Modus wechseln**
   Nach dem ersten Start über die auf dem Monitor angezeigte IP-Adresse die WebUI öffnen und unter
   **Einstellungen → Systemsteuerung → Zentralen-Wartung → Neustart im Recovery Modus** in das Recovery-System wechseln.

6. **Recovery-WebUI öffnen & „Clone System“**
   Im Browser die Recovery-WebUI unter derselben IP-Adresse aufrufen und **„Clone System“** auswählen.
   ![](images/nuc/nuc-schritt1.png)

7. **Zielgerät wählen**
   Im Drop-down stehen alle erkannten **internen Datenträger** zur Auswahl. Das **Zielgerät** auswählen, auf das das System vom USB-Stick **geklont** werden soll.
   ![](images/nuc/nuc-schritt2.png)

8. **Kopiervorgang durchführen**
   Den **Cloning-Prozess** starten und **vollständig abwarten**, bis die Erfolgsmeldung erscheint.
   ![](images/nuc/nuc-schritt3.png)

9. **Erststart von interner SSD/Festplatte**
   Das System **herunterfahren**, den **USB-Stick entfernen** und das System **nur mit dem Ziel-Datenträger** starten.

10. **WebUI aufrufen & Funkmodul prüfen**
    OpenCCU sollte nun normal hochfahren. Die WebUI ist unter **`http://openccu/`** (oder der per DHCP vergebenen IP) erreichbar. Ein angeschlossenes **USB-Funkmodul** (z. B. `HmIP-RFUSB` oder `HB-RF-USB-2`) sollte direkt erkannt werden; ein `HB-RF-ETH` wird unter **Einstellungen → Systemsteuerung → Erweiterte Einstellungen → IP-Adresse (HB-RF-ETH)** eingebunden (siehe [HB-RF-ETH-Anbindung](Experten-Features#hb-rf-eth-anbindung)). Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-generic-x86_64.zip`- bzw. `*-generic-aarch64.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
