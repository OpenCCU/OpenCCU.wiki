<img src="images/ova/xen/xen-schritt0.png" width="250px" align="right">

Wenn du eine auf **XenServer** basierende Virtualisierungsumgebung wie **[XCP-ng](https://xcp-ng.org/)** einsetzt und darauf **OpenCCU** als virtuelle Maschine betreiben möchtest, kannst du mit der folgenden Schritt-für-Schritt-Anleitung eine **Grundinstallation** durchführen. Da es in der Xen-Welt verschiedene Wege gibt, VMs bereitzustellen, konzentriert sich diese Anleitung auf die Nutzung von **[Xen Orchestra (XOA)](https://xen-orchestra.com/)** als webbasiertes Administrations-Frontend.

## Voraussetzungen

* Ein XCP-ng- bzw. XenServer-System mit Xen Orchestra.
* Für die virtuelle Maschine: 2 CPU-Kerne, 2 GB Arbeitsspeicher und eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB).
* Ein [unterstütztes USB- bzw. netzwerkbasiertes Funkmodul](Einleitung#voraussetzungen), z. B. `HmIP-RFUSB`, `HB-RF-USB-2` oder `HB-RF-ETH`.

## Installation

1. **Download**
   Für XCP-ng/XenServer wird zur **Erstinstallation** die **`*.ova`** verwendet. Lade diese unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.
   > **Hinweis:** Die **`*-ova.zip`** wird ausschließlich für **spätere WebUI-basierte Updates** einer bereits installierten VM benötigt.

2. **OVA importieren / Einstellungen wählen**
   Importiere die **`*.ova`** über die XOA-Oberfläche. Während des Imports kannst du Parameter wie **Name**, **RAM**, **CPU-Zuweisung** usw. festlegen.
   ![](images/ova/xen/xen-schritt1.png)

3. **Importierte VM prüfen**
   Öffne nach dem Import die **VM-Einstellungen** in XOA und kontrolliere die Konfiguration. Passe sie bei Bedarf an (z. B. Netzwerkanbindung, Autostart) und vergrößere die virtuelle Festplatte auf z. B. **8 GB**.
   ![](images/ova/xen/xen-schritt2.png)

4. **USB-Passthrough konfigurieren (optional)**
   Soll ein USB-Funkmodul (z. B. ein **`HB-RF-USB-2`**) direkt an die VM durchgereicht werden, sind die folgenden Schritte in der **XCP-ng-Konsole** erforderlich:

   4.1 **Angeschlossene USB-Geräte anzeigen**
   ```sh
   xe pusb-list
           uuid ( RO): 20721c7a-15f1-fe8e-2236-0f824038106f
           [...]
   ```

   4.2 **Passthrough aktivieren** (UUID aus 4.1 einsetzen)
   ```sh
   xe pusb-param-set uuid=20721c7a-15f1-fe8e-2236-0f824038106f passthrough-enabled=true
   ```

   4.3 **USB-Gruppe und VM-UUID ermitteln**
   ```sh
   xe usb-group-list PUSB-uuids=20721c7a-15f1-fe8e-2236-0f824038106f
       uuid ( RO): fd897da8-8865-9af1-c47e-f3071522164f
       [...]
   ```
   ```sh
   xe vm-list
           uuid ( RO): 7cac1802-3a63-f855-6ffa-3884cedf1ae1
     name-label ( RW): OpenCCU
    power-state ( RO): halted
   ```

   4.4 **USB-Gerät der VM zuweisen**
   ```sh
   xe vusb-create usb-group-uuid=fd897da8-8865-9af1-c47e-f3071522164f vm-uuid=7cac1802-3a63-f855-6ffa-3884cedf1ae1
   ```

5. **VM starten**
   Starte die VM über XOA. Unter **„Console“** solltest du den Startvorgang sehen. Die in OpenCCU bereits integrierten **Xen Guest Utilities** sorgen dafür, dass XOA u. a. die IP-Adresse der VM anzeigen kann. Die WebUI ist anschließend unter **`http://openccu/`** (oder der per DHCP vergebenen IP-Adresse) erreichbar. Danach helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.
   ![](images/ova/xen/xen-schritt0.png)

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-ova.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
