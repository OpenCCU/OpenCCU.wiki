<img src="images/ova/xen/xen-schritt0.png" width="250px" align="right">

Wenn du eine auf **XenServer** basierende Virtualisierungsumgebung wie **[XCP-ng](https://xcp-ng.org/)** einsetzt und darauf **OpenCCU** als virtuelle Maschine betreiben möchtest, kannst du mit der folgenden Schritt‑für‑Schritt‑Anleitung eine **Grundinstallation** durchführen. Da es in der Xen‑Welt verschiedene Wege gibt, VMs bereitzustellen, konzentriert sich diese Anleitung auf die Nutzung von **[Xen Orchestra (XOA)](https://xen-orchestra.com/)** als webbasiertes Administrations‑Frontend.

---

## Schritt‑für‑Schritt

1. **Download**  
   Für XCP‑ng/XenServer sollte zur **Erstinstallation** die **`*.ova`** verwendet werden. Lade diese unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.  
   > **Hinweis:** Die **`*.zip`** wird ausschließlich für **spätere WebUI‑basierte Updates** einer bereits installierten VM benötigt. Für die Grundinstallation genügt die **`*.ova`**.

2. **OVA importieren / Einstellungen wählen**  
   Importiere die **`*.ova`** über die XOA‑Oberfläche. Während des Imports kannst du Parameter wie **Name**, **RAM**, **CPU‑Zuweisung** usw. festlegen.  
   ![](images/ova/xen/xen-schritt1.png)

3. **Importierte VM prüfen**  
   Öffne nach dem Import die **VM‑Einstellungen** in XOA und kontrolliere die Konfiguration. Passe sie bei Bedarf an (z. B. Netzwerkanbindung, Autostart).  
   ![](images/ova/xen/xen-schritt2.png)

4. **USB‑Passthrough für HB‑RF‑USB konfigurieren (optional)**  
   Soll ein **HB‑RF‑USB**‑Adapter direkt an die VM durchgereicht werden, sind die folgenden Schritte in der **XCP‑ng‑Konsole** erforderlich:

   4.1 **Angeschlossene USB‑Geräte anzeigen**  
   ```sh
   xe pusb-list
           uuid ( RO): 20721c7a-15f1-fe8e-2236-0f824038106f
           [...]
   ```

   4.2 **Passthrough aktivieren** (UUID aus 4.1 einsetzen)  
   ```sh
   xe pusb-param-set uuid=20721c7a-15f1-fe8e-2236-0f824038106f passthrough-enabled=true
   ```

   4.3 **USB‑Gruppe und VM‑UUID ermitteln**  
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

   4.4 **USB‑Gerät der VM zuweisen**  
   ```sh
   xe vusb-create usb-group-uuid=fd897da8-8865-9af1-c47e-f3071522164f vm-uuid=7cac1802-3a63-f855-6ffa-3884cedf1ae1
   ```

5. **VM starten**  
   Starte die VM über XOA. Unter **„Console“** solltest du den Boot‑Vorgang sehen – ähnlich wie bei einem Raspberry Pi.  
   ![](images/ova/xen/xen-schritt0.png)
