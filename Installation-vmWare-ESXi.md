<img src="images/ova/esxi/esxi-schritt0.png" width="250px" align="right">

Wenn du **VMware ESXi** (ab Version **5.0**) als Virtualisierungsumgebung einsetzt, kannst du mit den folgenden Schritten eine **Grundinstallation von OpenCCU** vornehmen.

> **Hinweis:** Für die **Erstinstallation** wird die **`*.ova`** verwendet. Die **`*.zip`** ist **nur** für **spätere WebUI-basierte Updates** einer bereits installierten VM notwendig.

---

## Schritt-für-Schritt

1. **Download**  
   Lade die passende **`*.ova`** unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.  
   *Die `*.zip` wird ausschließlich für spätere Updates benötigt.*

2. **VM aus OVA importieren**  
   Melde dich im **ESXi-Host-Client** (Weboberfläche) an und wähle  
   **„Host → VM erstellen/registrieren → Eine virtuelle Maschine aus einer OVF/OVA-Datei importieren“**.  
   ![](images/ova/esxi/esxi-schritt1.png)

3. **OVA auswählen & VM benennen**  
   Vergib einen **Namen** für die VM und wähle die heruntergeladene **`*.ova`** aus.  
   ![](images/ova/esxi/esxi-schritt2.png)

4. **Speicherort auswählen**  
   Wähle das **Ziel-Datastore-Volume** für die neue VM.  
   ![](images/ova/esxi/esxi-schritt3.png)

5. **Bereitstellungsoptionen anpassen**  
   Deaktiviere **„Automatisch einschalten“**, damit vor dem ersten Start noch Feineinstellungen möglich sind.  
   ![](images/ova/esxi/esxi-schritt4.png)

6. **Überprüfen & Import starten**  
   Prüfe die Zusammenfassung und starte den Import.  
   ![](images/ova/esxi/esxi-schritt5.png)

7. **Konfiguration bearbeiten (nach dem Import)**  
   Öffne **„Bearbeiten“** in den VM-Einstellungen:
   - **USB-Funkmodul zuweisen (optional):** Unter **„Anderes Gerät hinzufügen“** dein **HB-RF-USB**, **HmIP-RFUSB** o. ä. auswählen und der VM **durchreichen**.  
   - **Virtuelle Festplattengröße anpassen:** Trage bei Bedarf eine größere Kapazität ein (empfohlen **≥ 16 GB**), damit `/usr/local` ausreichend Platz hat.  
   ![](images/ova/esxi/esxi-schritt6.png)

8. **Erster Start**  
   Starte die VM. In der **virtuellen Konsole** solltest du den Bootvorgang sehen. Nach erfolgreichem Start bezieht OpenCCU eine IP-Adresse; rufe die WebUI unter **`http://openccu/`** (oder über die vom DHCP vergebene **IP-Adresse**) auf.
