Hyper-V ist ein Hypervisor von Microsoft, quasi das Microsoft-Pendant zu VMware ESXi bzw. Workstation.
Nutzen kann man Hyper-V ab Windows 10 Pro (10 Home hat Hyper-V nicht an Bord) oder den kostenlosen Hyper-V Server, der auf eigener Hardware installiert wird.

**Warnung vorab**: Es ist nicht möglich, USB-Geräte in Hyper-V-VMs zu verbinden. Es muss also zwingend eine Netzwerk-basierte Funklösung her, wie z.B. ein LAN-Gateway (kein HmIP/HmIPW), oder das [HB-RF-ETH](https://github.com/alexreinert/PCB#hb-rf-eth) + Funkmodul (ab ca. Februar 2021 sind Treiber für das HB-RF-ETH in RaspberryMatic enthalten).

# Voraussetzungen / Vorarbeiten
* Hyper-V entweder als Rolle unter Windows 10 (ab Pro) oder als eigenständiger Server
* Aktuelle OVA-Datei aus dem [Releases-Bereich](../../releases) (nicht die ova.zip, die ist dann für spätere Updates!)
* Da Hyper-V mit OVA- bzw. den darin enthaltenen VMDK-Dateien nichts anfangen kann, muss diese vorher in das Microsoft-Format VHD bzw. VHDX konvertiert werden. Dazu die heruntergeladene OVA entpacken (z.B. mit 7Zip) und die enthaltene VMDK-Datei konvertieren in VHD oder VHDX (z.B. mit dem Startwind V2V Converter).

# Installationsschritte zum Aufsetzen einer RaspberryMatic unter Hyper-V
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
   
   **Dieser Schritt ist sehr wichtig, vergisst man ihn startet RaspberryMatic wegen Platzmangels nicht richtig und bringt komische Fehler!**
7. **Erster Start:** Über die Hyper-V-Konsole sieht man nach dem Boot nur einen blinkenden Cursor auf schwarzem Grund, mit der Tastenkombination ALT+F2 kann man sich aber weitere Infos zum Bootvorgang anzeigen lassen und ggf. Fehlern auf die Spur kommen.

# Updates
Updates werden [ganz normal über die WebUI](../Administration#firmware-updateupgrade) durchgeführt, hierzu die `...ova.zip`-Datei aus dem Download-Bereich verwenden.