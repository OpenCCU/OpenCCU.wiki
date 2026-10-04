<img src="images/ova/player/player_schritt0.jpg" width="250px" align="right">

Setzt man **VMware Workstation** (bzw. den früheren **VMware Workstation Player**) zur Virtualisierung unter Windows oder Linux ein, kann man mit der folgenden Schritt-für-Schritt-Anleitung eine **Grundinstallation** eines virtuellen **OpenCCU**-Systems vornehmen.

> [!NOTE]
> Der **VMware Workstation Player** wird von Broadcom nicht mehr angeboten. Stattdessen steht **VMware Workstation Pro** für die private Nutzung kostenlos zur Verfügung. Die folgende Anleitung gilt sinngemäß für beide Varianten.

## Voraussetzungen

* Ein Rechner mit installiertem **VMware Workstation Pro** bzw. **Workstation Player**.
* Für die virtuelle Maschine: 2 CPU-Kerne, 2 GB Arbeitsspeicher und eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB).
* Ein [unterstütztes USB- bzw. netzwerkbasiertes Funkmodul](Einleitung#voraussetzungen), z. B. `HmIP-RFUSB`, `HB-RF-USB-2` oder `HB-RF-ETH`.

## Installation

1. **Download**
   Für die Installation wird die **`*.ova`** verwendet. Lade sie unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.
   *Hinweis:* Die **`*-ova.zip`** wird ausschließlich für **spätere WebUI-basierte Updates** einer bereits installierten VM benötigt.

2. **OVA entpacken**
   Falls sich die **`*.ova`** nicht direkt öffnen lässt, entpacke die Datei mit einem geeigneten Tool (z. B. **7-Zip**, **tar**). Es entstehen die drei Dateien **`OpenCCU.ovf`**, **`OpenCCU.vmdk`** und **`OpenCCU.mf`**. Die **`OpenCCU.mf`** bitte **löschen**.

3. **Virtuelle Maschine über `*.ovf` importieren**
   In der Oberfläche von VMware Workstation **„Open a Virtual Machine“** wählen und im folgenden Dialog die **`*.ova`** bzw. die **`OpenCCU.ovf`** aus dem vorherigen Schritt auswählen.
   ![](images/ova/player/player_schritt1.jpg)

4. **Speicherort auswählen**
   Im nächsten Fenster einen **Namen** für die VM vergeben, den **Zielspeicherort** auswählen und mit **„Import“** abschließen.
   ![](images/ova/player/player_schritt2.jpg)

5. **Maschineneinstellungen öffnen**
   Die VM erscheint nun in der Übersicht. Wähle sie aus und klicke auf **„Edit virtual machine settings“**.
   ![](images/ova/player/player_schritt3.jpg)

6. **USB-Konfiguration und Festplatte anpassen**
   Unter **„USB Controller“** die **USB compatibility** von **USB 1.1** auf **USB 2.0** (oder höher) ändern. Unter **„Hard Disk“** kann über **„Expand…“** die virtuelle Festplatte vergrößert werden (empfohlen **8 GB**). Anschließend mit **„OK“** speichern.
   ![](images/ova/player/player_schritt4.jpg)

7. **USB-Gerät automatisch verbinden (optional)**
   Damit das USB-Funkmodul bei jedem Start automatisch mit der VM verbunden wird, im Zielverzeichnis der VM die **`*.vmx`**-Datei mit einem Text-Editor öffnen und am Ende eine Zeile mit der USB-Kennung (Vendor-ID:Product-ID) des Funkmoduls hinzufügen, z. B. für einen **`HmIP-RFUSB`**:
   ```
   usb.autoConnect.device0 = "0x1b1f:0xc020"
   ```
   Die USB-Kennungen der gängigen Funkmodule lauten:

   | Funkmodul | USB-Kennung |
   | --- | --- |
   | `HmIP-RFUSB` | `0x1b1f:0xc020` |
   | `HB-RF-USB` | `0x0403:0x6f70` |
   | `HB-RF-USB-2` | `0x10c4:0x8c07` |

8. **Erster Start**
   Jetzt kann die virtuelle OpenCCU **gestartet** werden. In der virtuellen Konsole ist der **Startvorgang** zu sehen. Danach meldet sich die VM mit einer **IP-Adresse** im Netzwerk. Öffne anschließend in einem Webbrowser die **WebUI** unter **`http://openccu/`** (alternativ über die per DHCP vergebene **IP-Adresse**). Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-ova.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
