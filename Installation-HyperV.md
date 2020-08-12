Hyper-V ist ein Hypervisor von Microsoft, quasi das Microsoft-Pendant zu VMware ESXi bzw. Workstation.
Nutzen kann man Hyper-V ab Windows 10 Pro (10 Home hat Hyper-V nicht an Bord) oder den kostenlosen Hyper-V Server, der auf eigener Hardware installiert wird.

**Warnung vorab**: Es ist nicht möglich, USB-Geräte in Hyper-V-VMs zu verbinden. Es muss also zwingend eine Netzwerk-basierte Funklösung her, wie z.B. ein LAN-Gateway (kein HmIP/HmIPW), oder das HB-RF-ETH (Stand August 2020 sind allerdings leider noch keine Treiber für das HB-RF-ETH in RaspberryMatic enthalten).

# Voraussetzungen
* Hyper-V entweder als Rolle unter Windows 10 (ab Pro) oder als eigenständiger Server
* Aktuelle OVA-Datei aus dem [Releases-Bereich](../../releases) (nicht die ova.zip, die ist dann für spätere Updates!)
* Auf irgendeine Weise die OVA entpacken (z.B. 7Zip) und die enthaltene VMDK-Datei konvertieren in VHD oder VHDX (z.B. mit dem Startwind V2V Converter)

# Installationsschritte zum Aufsetzen einer RaspberryMatic unter Hyper-V
1. VHDX-Datei irgendwo auf dem Hyper-V-Server ablegen
2. Neuen virtuellen Computer in Hyper-V anlegen, Name und Speicherpfad nach Gusto vergeben:
   ![](images/ova/hyperv/hyperv-schritt2.png)
3. Generation 1 auswählen (RaspberryMatic kann aktuell kein UEFI, was für Gen2-VMs zwingend erforderlich wäre):
   ![](images/ova/hyperv/hyperv-schritt3.png)
4. "Vorhandene virtuelle Festplatte" auswählen und den Pfad zur vhdx angeben:
   ![](images/ova/hyperv/hyperv-schritt4.png)
5. VM speichern und gleich nochmal die virtuelle Festplatte bearbeiten:
   ![](images/ova/hyperv/hyperv-schritt5.png)
6. Im folgenden Dialog "Erweitern" auswählen (wir wollen ja dass nachher genügend Speicherplatz für unser System zur Verfügung steht):
   ![](images/ova/hyperv/hyperv-schritt6.png)
7. Größe anpassen auf die gewünschte Größe (empfehlenswert sind mind. 16GB):
   ![](images/ova/hyperv/hyperv-schritt7.png)
8. VM starten und freuen.