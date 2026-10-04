<img src="images/ova/esxi/esxi-schritt0.png" width="250px" align="right">

Wenn du **VMware ESXi** als Virtualisierungsumgebung einsetzt, kannst du mit den folgenden Schritten eine **Grundinstallation von OpenCCU** vornehmen.

> [!NOTE]
> Nach der Übernahme von VMware durch Broadcom haben sich die Lizenzbedingungen für VMware ESXi mehrfach geändert. Bitte vorab prüfen, unter welchen Bedingungen die eingesetzte ESXi-Version genutzt werden kann.

## Voraussetzungen

* Ein VMware-ESXi-Host ab Version **5.5**.
* Für die virtuelle Maschine: 2 CPU-Kerne, 2 GB Arbeitsspeicher und eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB).
* Ein [unterstütztes USB- bzw. netzwerkbasiertes Funkmodul](Einleitung#voraussetzungen), z. B. `HmIP-RFUSB`, `HB-RF-USB-2` oder `HB-RF-ETH`.

> **Hinweis:** Für die **Erstinstallation** wird die **`*.ova`** verwendet. Die **`*-ova.zip`** ist **nur** für **spätere WebUI-basierte Updates** einer bereits installierten VM notwendig.

## Installation

1. **Download**
   Lade die aktuelle **`*.ova`** unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.

2. **VM aus OVA importieren**
   Melde dich im **ESXi-Host-Client** (Weboberfläche) an und wähle
   **„Host → VM erstellen/registrieren → Eine virtuelle Maschine aus einer OVF/OVA-Datei importieren“**.
   ![](images/ova/esxi/esxi-schritt1.png)

3. **OVA auswählen & VM benennen**
   Vergib einen **Namen** für die VM und wähle die heruntergeladene **`*.ova`** aus.
   ![](images/ova/esxi/esxi-schritt2.png)

4. **Speicherort auswählen**
   Wähle den **Ziel-Datastore** für die neue VM.
   ![](images/ova/esxi/esxi-schritt3.png)

5. **Bereitstellungsoptionen anpassen**
   Deaktiviere **„Automatisch einschalten“**, damit vor dem ersten Start noch Feineinstellungen möglich sind.
   ![](images/ova/esxi/esxi-schritt4.png)

6. **Überprüfen & Import starten**
   Prüfe die Zusammenfassung und starte den Import.
   ![](images/ova/esxi/esxi-schritt5.png)

7. **Konfiguration bearbeiten (nach dem Import)**
   Öffne **„Bearbeiten“** in den VM-Einstellungen:
   - **USB-Funkmodul zuweisen (optional):** Unter **„Anderes Gerät hinzufügen“** dein **`HmIP-RFUSB`**, **`HB-RF-USB-2`** o. ä. auswählen und der VM **durchreichen**.
   - **Virtuelle Festplattengröße anpassen:** Die Kapazität der virtuellen Festplatte vergrößern (empfohlen **8 GB**), damit `/usr/local` ausreichend Platz hat.
   ![](images/ova/esxi/esxi-schritt6.png)

8. **Erster Start**
   Starte die VM. In der **virtuellen Konsole** solltest du den Startvorgang sehen. Nach erfolgreichem Start bezieht OpenCCU eine IP-Adresse; rufe die WebUI unter **`http://openccu/`** (oder über die per DHCP vergebene **IP-Adresse**) auf. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates erfolgen über die [Updatefunktion der WebUI](Administration#firmware-updateupgrade) bzw. manuell mit dem `*-ova.zip`-Archiv.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
