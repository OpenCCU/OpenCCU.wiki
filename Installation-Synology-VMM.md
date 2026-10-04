<img src="images/ova/synology/synology-schritt0.png" width="250px" align="right">

Wenn du bereits ein von **Synology** vertriebenes **DiskStation**-NAS besitzt und darauf das Zusatzpaket **[Virtual Machine Manager (VMM)](https://www.synology.com/de-de/dsm/feature/virtual_machine_manager)** nutzen kannst, lässt sich damit eine **virtuelle OpenCCU** komfortabel bereitstellen. Die folgende Schritt-für-Schritt-Anleitung führt durch die **Grundinstallation**.

## Voraussetzungen

* Ein Synology-NAS mit installiertem **Virtual Machine Manager**.
* Für die virtuelle Maschine: 2 CPU-Kerne, 2 GB Arbeitsspeicher und eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB).
* Ein [unterstütztes USB- bzw. netzwerkbasiertes Funkmodul](Einleitung#voraussetzungen), z. B. `HmIP-RFUSB`, `HB-RF-USB-2` oder `HB-RF-ETH`.

> **Hinweis:** Für die **Erstinstallation** unter Synology VMM wird die **`*.ova`** benötigt. Die **`*-ova.zip`** dient ausschließlich für **spätere WebUI-basierte Updates** der bereits installierten VM.

## Installation

1. **Download**
   Lade die aktuelle **`*.ova`** unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.

2. **Virtuelle Maschine importieren**
   Melde dich in der Synology-Weboberfläche an, öffne **Virtual Machine Manager** und lege über **„Virtuelle Maschine → Importieren“** eine neue VM an.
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
   Lege die gewünschte Größe der virtuellen Festplatte fest (mindestens **6 GB**, empfohlen **8 GB**) und aktiviere die Checkbox unten.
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
    Weise der VM das verwendete **USB-Funkmodul** (z. B. **`HB-RF-USB-2`**) zu.
    ![](images/ova/synology/synology-schritt8.png)

12. **Erster Start**
    Starte die VM. In der **virtuellen Konsole** sollte der Startvorgang sichtbar sein. Nach erfolgreichem Start bezieht OpenCCU eine IP-Adresse; rufe die WebUI unter **`http://openccu/`** auf (alternativ die per DHCP vergebene IP-Adresse). Auf der Hilfe-Seite der WebUI lassen sich die technischen Informationen anzeigen, unter denen auch das durchgereichte Funkmodul ersichtlich sein sollte. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-ova.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
