**Hyper-V** ist Microsofts Virtualisierungslösung und funktional das Gegenstück zu VMware ESXi bzw. Workstation. Sie steht unter **Windows 10/11 Pro/Enterprise** (als „Rolle/Feature“) sowie auf **Windows Server** zur Verfügung.

> [!IMPORTANT]
> Hyper-V kann **keine USB-Geräte** vom Host an virtuelle Maschinen **durchreichen**. Für OpenCCU muss daher zwingend eine **netzwerkbasierte** Funkanbindung genutzt werden – z. B. der **[HB-RF-ETH](https://github.com/alexreinert/PCB#hb-rf-eth)** in Kombination mit einem Funkmodul (`RPI-RF-MOD`) **oder** ein **BidCos-RF LAN-Gateway** (nur klassisches *HomeMatic*, **kein** Homematic IP / Homematic IP Wired).

## Voraussetzungen

- Hyper-V als **Rolle/Feature** unter Windows 10/11 Pro/Enterprise oder auf einem Windows Server.
- Für die virtuelle Maschine: 2 CPU-Kerne, 2 GB Arbeitsspeicher und eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB).
- Die aktuelle OpenCCU-**`*.ova`** aus dem **[Releases-Bereich](https://github.com/OpenCCU/OpenCCU/releases/latest)**.
- Da Hyper-V keine OVA/VMDK importieren kann, die OVA **entpacken** (z. B. mit *7-Zip*) und die enthaltene **`OpenCCU.vmdk`** in **VHD/VHDX** **konvertieren**, z. B. mit dem **[StarWind V2V Converter](https://www.starwindsoftware.com/starwind-v2v-converter)** oder mit `qemu-img convert -O vhdx OpenCCU.vmdk OpenCCU.vhdx`.

## Installation

1. **VHD(X) bereitstellen**
   Die konvertierte VHD/VHDX auf dem Hyper-V-Host ablegen (Standard: `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks` – jeder andere Pfad ist ebenfalls möglich).

2. **VM anlegen**
   In der Hyper-V-Manager-Konsole **Neu → Virtueller Computer…** wählen, **Name** und **Speicherort** festlegen.
   ![Name und Pfad](images/ova/hyperv/hyperv-schritt2.png)

3. **Generation wählen**
   **Generation 1** auswählen.
   ![Generation](images/ova/hyperv/hyperv-schritt3.png)

4. **Arbeitsspeicher & Netzwerk**
   Im Assistenten **2048 MB Arbeitsspeicher** und den passenden **virtuellen Switch** (externes Netzwerk) wählen.

5. **Virtuelle Festplatte zuordnen**
   **Vorhandene virtuelle Festplatte verwenden** und den Pfad zur **VHD/VHDX** angeben.
   ![VHD wählen](images/ova/hyperv/hyperv-schritt4.png)

6. **VM speichern & Datenträger vergrößern**
   Nach dem Anlegen im Hyper-V-Manager die VM markieren → **Einstellungen…** → **Festplatte** → **Bearbeiten…** und **Erweitern** wählen. Eine ausreichende Größe festlegen (empfohlen **8 GB**).
   ![VHD bearbeiten](images/ova/hyperv/hyperv-schritt5.png)
   ![VHD erweitern](images/ova/hyperv/hyperv-schritt6.png)
   ![VHD Größe](images/ova/hyperv/hyperv-schritt7.png)

7. **Erster Start / Diagnose**
   Die VM starten. In der Konsolenanzeige ist unter Umständen nur ein **blinkender Cursor** zu sehen. Mit **`ALT` + `F2`** lassen sich zusätzliche Informationen zum Startvorgang einblenden, um ggf. Fehler zu identifizieren. Nach erfolgreichem Start ist die WebUI unter **`http://openccu/`** (oder der per DHCP vergebenen IP-Adresse) erreichbar. Anschließend den `HB-RF-ETH` unter **Einstellungen → Systemsteuerung → Erweiterte Einstellungen → IP-Adresse (HB-RF-ETH)** einbinden (siehe [HB-RF-ETH-Anbindung](Experten-Features#hb-rf-eth-anbindung)) bzw. das LAN-Gateway konfigurieren. Danach helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

## Updates

Updates werden wie gewohnt **[über die WebUI](Administration#firmware-updateupgrade)** durchgeführt. Verwende hierfür die passende **`*-ova.zip`** aus dem **[Releases-Bereich](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

## Deinstallation

Hinweise zur Deinstallation finden sich unter [Deinstallation](Deinstallation).
