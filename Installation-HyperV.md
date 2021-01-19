Hyper-V ist ein Hypervisor von Microsoft, quasi das Microsoft-Pendant zu VMware ESXi bzw. Workstation.
Nutzen kann man Hyper-V ab Windows 10 Pro (10 Home hat Hyper-V nicht an Bord) oder den kostenlosen Hyper-V Server, der auf eigener Hardware installiert wird.

**Hinweis**: Es ist nicht möglich, USB-Geräte vom Hostsystem in Hyper-V-VMs durchzureichen. Es muss daher zwingend eine Netzwerk-basierte Funklösung eingesetzt werden. Die kann z.B. ein BidCos-RF LAN-Gateway (kein homematicIP / homematicIP-Wired), oder das [HB-RF-ETH](https://github.com/alexreinert/PCB#hb-rf-eth) in Kombination mit einem Funkmodul eingesetzt werden.

# Voraussetzungen
* Hyper-V entweder als "Rolle" unter Windows 10 (ab Pro) oder als eigenständiger Server installieren.
* Aktuelle `*.ova`-Datei aus dem [Releases-Bereich](../releases) herunterladen.
* Da Hyper-V mit OVA- bzw. den darin enthaltenen VMDK-Dateien nichts anfangen kann, muss diese vorher in das Microsoft-Format VHD bzw. VHDX konvertiert werden. Dazu die heruntergeladene OVA entpacken (z.B. mit 7Zip) und die enthaltene VMDK-Datei in eine VHD/VHDX-Datei konvertieren (z.B. mittels [Startwind V2V Converter](https://www.starwindsoftware.com/starwind-v2v-converter)).

# Installationsschritte
1. **Bereitstellen:** VHD(X)-Datei auf dem Hyper-V-Server ablegen (Standardpfad ist `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks`, kann aber jeder beliebige Pfad auf dem Computer sein).
2. **VM erstellen:** In der Hyper-V-Konsole rechts auf `Neu` -> `Virtueller Computer...`, Name und Speicherpfad vergeben.
   ![Name und Pfad](images/ova/hyperv/hyperv-schritt2.png)
3. **Generation angeben:** RaspberryMatic unterstützt kein UEFI-Boot unter Hyper-V, was für Gen2-VMs erforderlich wäre, daher muss zwingend `Generation 1` ausgewählt werden.
   ![Generation](images/ova/hyperv/hyperv-schritt3.png)
4. **Festplatte:** `Vorhandene virtuelle Festplatte` auswählen und den Pfad zur VHD(X) angeben.
   ![VHD wählen](images/ova/hyperv/hyperv-schritt4.png)
5. **Speichern:** VM speichern und gleich nochmal die virtuelle Festplatte bearbeiten
   ![VHD bearbeiten](images/ova/hyperv/hyperv-schritt5.png)
6. **Festplatte erweitern:** Im folgenden Dialog `Erweitern` auswählen um die virtuelle Festplatte zu vergrößern und eine ausreichende Größe auswählen (empfehlenswert sind mind. 16GB).
   ![VHD vergrößern](images/ova/hyperv/hyperv-schritt6.png)
   ![VHD Größe](images/ova/hyperv/hyperv-schritt7.png)
   
   **Dieser Schritt ist wichtig! Vergisst man ihn, startet RaspberryMatic wegen Platzmangels nicht richtig und gibt Fehlermeldungen aus.**
7. **Erster Start:** Über die Hyper-V-Konsole sieht man nach dem Boot nur einen blinkenden Cursor auf schwarzem Grund, mit der Tastenkombination ALT+F2 kann man sich aber weitere Infos zum Bootvorgang anzeigen lassen und ggf. Fehlern auf die Spur kommen.

# Updates
Updates werden wie üblich [über die WebUI](Administration#firmware-updateupgrade) durchgeführt. Hierzu die `*-ova.zip`-Datei aus dem Download-Bereich verwenden und anhand der verlinkten Updateanleitung vorgehen.
