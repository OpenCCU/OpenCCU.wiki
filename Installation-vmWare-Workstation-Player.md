<img src="images/ova/player/player_schritt0.jpg" width="250px" align="right">

Setzt man den von **VMware** für Windows vertriebenen **VMware Workstation Player** zur Virtualisierung von x86-Maschinen ein, kann man mit der folgenden Schritt-für-Schritt-Anleitung eine **Grundinstallation** eines virtuellen **OpenCCU**-Systems vornehmen.

1. **Download**  
   Für die Installation mit VMware Workstation Player sollte die **`*.ova`** verwendet werden. Lade sie unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.  
   *Hinweis:* Die **`*.zip`** wird ausschließlich für **spätere WebUI-basierte Updates** einer bereits installierten VM benötigt. Für die **Erstinstallation** genügt die **`*.ova`**.

2. **OVA entpacken**  
   Aufgrund von Einschränkungen in VMware Workstation Player kann die **`*.ova`** aktuell **nicht direkt** importiert werden. Entpacke die Datei daher mit einem geeigneten Tool (z. B. **7-Zip**, **WinRAR**, **tar**). Es entstehen drei Dateien (**`*.ovf`**, **`*.vmdk`**, **`*.mf`**). Die **`*.mf`** bitte **löschen**.

3. **Virtuelle Maschine über `*.ovf` importieren**  
   In der Oberfläche von VMware Workstation Player **„Open a Virtual Machine“** wählen und im folgenden Dialog die **`*.ovf`** aus dem Zielpfad des **vorherigen Schritts** auswählen.  
   ![](images/ova/player/player_schritt1.jpg)

4. **Speicherort auswählen**  
   Im nächsten Fenster einen **Namen** für die VM vergeben, den **Zielspeicherort** auswählen und mit **„Import“** abschließen.  
   ![](images/ova/player/player_schritt2.jpg)

5. **Maschineneinstellungen öffnen**  
   Die VM erscheint nun in der Übersicht. Wähle sie aus und klicke auf **„Edit virtual machine settings“**.  
   ![](images/ova/player/player_schritt3.jpg)

6. **USB-Konfiguration anpassen**  
   Unter **„USB Controller“** die **USB compatibility** von **USB 1.1** auf **USB 2.0** ändern und mit **„OK“** speichern.  
   ![](images/ova/player/player_schritt4.jpg)

7. **USB-Gerät automatisch verbinden (optional)**  
   Öffne im Zielverzeichnis der VM die **`*.vmx`**-Datei mit einem Text-Editor und füge am Ende folgende Zeile hinzu (Beispiel für **HB-RF-USB**):
   ```
   usb.autoConnect.device0 = "0x1B1F:0xC020"
   ```
   Die korrekte Geräte-Kennung (Vendor/Product IDs) lässt sich wie in diesem VMware-Artikel beschrieben ermitteln:  
   <https://kb.vmware.com/s/article/1648>

8. **Erster Start**  
   Jetzt kann die virtuelle OpenCCU **gestartet** werden. In der virtuellen Konsole/auf dem Bildschirm siehst du den **Bootvorgang**. Danach sollte sich die VM mit einer **neuen IP-Adresse** im Netzwerk melden. Öffne anschließend in einem Webbrowser die **WebUI** unter **`http://openccu/`** (alternativ über die vom DHCP vergebene **IP-Adresse**).
