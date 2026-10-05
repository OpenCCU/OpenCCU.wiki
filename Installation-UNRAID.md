<img src="images/ova/qemu/qemu-schritt0.png" width="250px" align="right">

Mit **[Unraid](https://unraid.net/)** kannst du eine **virtuelle OpenCCU** komfortabel betreiben. Die folgende Anleitung beschreibt die **Grundinstallation** einer OpenCCU-VM unter Unraid.

## Voraussetzungen

* Ein Unraid-System mit aktivierter VM-Unterstützung.
* Für die virtuelle Maschine: 2 CPU-Kerne, 2 GB Arbeitsspeicher und eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB).
* Ein [unterstütztes USB- bzw. netzwerkbasiertes Funkmodul](Einleitung#voraussetzungen), z. B. `HmIP-RFUSB`, `HB-RF-USB-2` oder `HB-RF-ETH`.

> **Hinweis:** Für die **Erstinstallation** unter Unraid wird die **`*.ova`** verwendet. Die **`*-ova.zip`** ist ausschließlich für **spätere WebUI-basierte Updates** einer bereits installierten VM gedacht.

## Installation

1. **Terminal öffnen**
   Die Einrichtung erfolgt teilweise auf der **Kommandozeile**. Öffne eine Konsole per **SSH** **oder** klicke in der Unraid-Weboberfläche oben rechts auf das **`>_`-Symbol**.

2. **Release herunterladen**
   Lade unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die aktuelle **`*.ova`** herunter.

3. **OVA entpacken**
   Unraid kann eine OVA nicht direkt importieren. Entpacke die OVA und lege die Dateien im VM-Verzeichnis ab:
   ```sh
   mkdir -p /mnt/user/domains/OpenCCU
   cd /mnt/user/domains/OpenCCU
   tar xvf /pfad/zur/OpenCCU-X.XX.XX.YYYYMMDD.ova
   ```
   Danach liegen die Dateien **`OpenCCU.vmdk`**, **`OpenCCU.ovf`** und **`OpenCCU.mf`** im Verzeichnis.

4. **VMDK → QCOW2 konvertieren**
   Wandle die VMDK in das für Unraid/QEMU passende **QCOW2**-Format um:
   ```sh
   qemu-img convert -O qcow2 OpenCCU.vmdk OpenCCU.qcow2
   ```

5. **QCOW2 vergrößern**
   Die virtuelle Festplatte der OVA ist 6 GB groß. Vergrößere sie z. B. auf **8 GB**, damit `/usr/local` ausreichend Platz hat:
   ```sh
   qemu-img resize OpenCCU.qcow2 8G
   ```

6. **VM in der Weboberfläche anlegen**
   Öffne **„VMS“ → „Add VM“ → „Linux“** und konfiguriere die neue VM wie folgt:
   - **Name:** `OpenCCU` (oder eigener Name)
   - **Logical CPUs:** mindestens **2 Kerne**
   - **Initial Memory:** **2048 MB**
   - **BIOS:** **SeaBIOS**
   - **Primary vDisk Location:** **Manual** → Pfad: **`/mnt/user/domains/OpenCCU/OpenCCU.qcow2`**
   - **Primary vDisk Bus:** **VirtIO**
   - **Machine:** **Q35-x.x**
   - **VNC Keyboard:** nach Wunsch (z. B. **German (de)**)
   - **USB Controller:** **2.0 (EHCI)**
   - **OS Install ISO:** *leer lassen*

   **USB-Funkmodul durchreichen (optional):**
   Aktiviere unter **USB Devices** die Checkbox beim verwendeten USB-Funkmodul (z. B. **„Future Technology Devices International HB-RF-USB (0403:6f70)“**), um es der VM zuzuweisen.

7. **Nicht benötigte Dateien aufräumen (optional)**
   Nach der Konvertierung wird nur noch die **`OpenCCU.qcow2`** benötigt. Die übrigen Dateien können gelöscht werden:
   ```sh
   rm -f OpenCCU.mf OpenCCU.ovf OpenCCU.vmdk
   ```

8. **Start & Autostart**
   Starte die VM. Aktiviere optional den **Autostart** (Schieberegler rechts neben der VM in der Liste). Verbinde dich bei Bedarf per **VNC** (über die Weboberfläche oder einen lokalen VNC-Client).

9. **WebUI aufrufen**
   Nach erfolgreichem Start bezieht die VM eine IP-Adresse. Öffne die OpenCCU-WebUI unter **`http://openccu/`** oder über die per DHCP vergebene **IP-Adresse**. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-ova.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
