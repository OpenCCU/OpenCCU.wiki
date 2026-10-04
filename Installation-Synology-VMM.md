<img src="images/ova/synology/synology-schritt0.png" width="250px" align="right">

Wenn du bereits ein von **Synology** vertriebenes **DiskStation**-NAS besitzt und darauf das Zusatzpaket **[Virtual Machine Manager (VMM)](https://www.synology.com/de-de/dsm/feature/virtual_machine_manager)** nutzen kannst, lässt sich damit eine **virtuelle OpenCCU** komfortabel bereitstellen. Die folgende Schritt-für-Schritt-Anleitung führt durch die **Grundinstallation**.

> **Hinweis:** Für die **Erstinstallation** unter Synology VMM wird die **`*.ova`** benötigt. Die **`*.zip`** dient ausschließlich für **spätere WebUI-basierte Updates** der bereits installierten VM.

## Installation

1. **Download**  
   Lade die aktuelle **`*.ova`** unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.  
   *Die `*.zip` wird erst für spätere Updates benötigt.*

2. **Virtuelle Maschine importieren**  
   Melde dich in der Synology-Weboberfläche an, öffne **Virtual Machine Manager**, und lege über **„Virtuelle Maschine → Importieren“** eine neue VM an.  
   ![](images/ova/synology/synology-schritt1.png)

3. **Importformat wählen**  
   Wähle als Importformat **„OVA“**.  
   ![](images/ova/synology/synology-schritt2.png)

4. **Importmethode auswählen**  
   Wähle **„Eine Datei vom PC hochladen“** und klicke auf **„Durchsuchen“**, um die zuvor geladene **`*.ova`** auszuwählen.  
   ![](images/ova/synology/synology-schritt3.png)

5. **Speicherort festlegen**  
   Wähle das **Ziel-Speichervolumen** für die neue VM.  
   ![](images/ova/synology/synology-schritt4.png)

6. **Konfiguration prüfen**  
   Prüfe die importierte Konfiguration und passe sie bei Bedarf an. Achte insbesondere darauf, unter **Grafikadapter** den Wert **„VMVGA“** zu wählen.  
   ![](images/ova/synology/synology-schritt5.png)

7. **Virtuelle Festplattengröße setzen**  
   Lege die gewünschte **initiale Größe** der virtuellen Festplatte fest (**Standard: 64 GB; Minimum: 4 GB**) und aktiviere die Checkbox unten.  
   ![](images/ova/synology/synology-schritt6.png)

8. **Festplatten-Controller wählen**  
   Klicke im selben Dialog auf das **Zahnradsymbol** und stelle als Festplattencontroller **„VirtIO SCSI-Controller“** ein.  
   ![](images/ova/synology/synology-schritt6.1.png)

9. **Netzwerkadapter konfigurieren**  
   Öffne erneut das **Zahnradsymbol** neben dem Netzwerkadapter und setze **„Modell“ → `virtio`**.  
   ![](images/ova/synology/synology-schritt6.2.png)

10. **USB-Controller hinzufügen**  
    Unter **„Andere Einstellungen“** sicherstellen, dass ein **USB-Controller** hinzugefügt ist.  
    ![](images/ova/synology/synology-schritt7.png)

11. **USB-Funkmodul zuweisen (optional)**  
    Weise der VM das verwendete **USB-Funkmodul** (z. B. **`HB-RF-USB`**) zu.  
    ![](images/ova/synology/synology-schritt8.png)

12. **Erststart**  
    Starte die VM. In der **virtuellen Konsole** sollte der Bootvorgang sichtbar sein. Nach erfolgreichem Start bezieht OpenCCU eine IP-Adresse; rufe die WebUI unter **`http://openccu/`** auf (alternativ die vom DHCP vergebene IP). Danach kann man sich via der Hilfe-Seite in der WebUI die technischen Infos anzeigen lassen, sodass heir auch das durchgereichte Funkmodul ersichtlich sein müsste.