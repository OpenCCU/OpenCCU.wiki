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
  ![rm-hv-1](https://user-images.githubusercontent.com/2418128/89940255-83b21280-dc19-11ea-9241-639932269589.png)
3. Generation 1 auswählen (RaspberryMatic kann aktuell kein UEFI, was für Gen2-VMs zwingend erforderlich wäre):
  ![rm-hv-2](https://user-images.githubusercontent.com/2418128/89940252-83b21280-dc19-11ea-8936-40d60508b882.png)
4. "Vorhandene virtuelle Festplatte" auswählen und den Pfad zur vhdx angeben:
  ![rm-hv-3](https://user-images.githubusercontent.com/2418128/89940248-8280e580-dc19-11ea-9e55-4fe173bdcabd.png)
5. VM speichern und gleich nochmal die virtuelle Festplatte bearbeiten:
  ![rm-hv-4](https://user-images.githubusercontent.com/2418128/89940261-84e33f80-dc19-11ea-86db-efb9fb8d2a6c.png)
6. Im folgenden Dialog "Erweitern" auswählen (wir wollen ja dass nachher genügend Speicherplatz für unser System zur Verfügung steht):
  ![rm-hv-5](https://user-images.githubusercontent.com/2418128/89940260-844aa900-dc19-11ea-9827-a3128b88841f.png)
7. Größe anpassen auf die gewünschte Größe (empfehlenswert sind mind. 16GB):
  ![rm-hv-6](https://user-images.githubusercontent.com/2418128/89940259-844aa900-dc19-11ea-8ad4-78e9a2667b28.png)
8. VM starten und freuen.