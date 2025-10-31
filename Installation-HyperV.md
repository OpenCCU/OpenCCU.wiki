**Hyper‑V** ist Microsofts Virtualisierungslösung und funktional das Gegenstück zu VMware ESXi bzw. Workstation/Player. Sie steht unter **Windows 10/11 Pro/Enterprise** (als „Rolle/Feature“) sowie auf **Windows Server** (und in dedizierten Hyper‑V‑Editionen) zur Verfügung.

> **Hinweis (USB‑Passthrough):**  
> Hyper‑V kann **keine USB‑Geräte** vom Host an VMs **durchreichen**. Für OpenCCU muss daher zwingend eine **netzwerkbasierte** Funk‑Anbindung genutzt werden – z. B. ein **BidCos‑RF LAN‑Gateway** (nur klassisches *HomeMatic*, **kein** Homematic IP / IP‑Wired) **oder** der **[HB‑RF‑ETH](https://github.com/alexreinert/PCB#hb-rf-eth)** in Kombination mit einem Funkmodul.

## Voraussetzungen

- Hyper‑V als **Rolle/Feature** unter Windows 10/11 Pro/Enterprise oder als **Serverinstallation** bereitstellen.
- Aktuelle OpenCCU‑**`*.ova`** aus dem **[Releases‑Bereich](https://github.com/OpenCCU/OpenCCU/releases)** herunterladen.
- Da Hyper‑V keine OVA/VMDK importieren kann, die OVA **entpacken** (z. B. mit *7‑Zip*) und die enthaltene **VMDK** in **VHD/VHDX** **konvertieren**, z. B. mit dem **[StarWind V2V Converter](https://www.starwindsoftware.com/starwind-v2v-converter)**.

## Installationsschritte

1. **VHD(X) bereitstellen**  
   Die konvertierte VHD/VHDX auf dem Hyper‑V‑Host ablegen (Standard: `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks` – jeder andere Pfad ist ebenfalls möglich).  
   ![VHD bereitstellen](images/ova/hyperv/hyperv-schritt2.png)

2. **VM anlegen**  
   In der Hyper‑V‑Manager‑Konsole **Neu → Virtueller Computer…** wählen, **Name** und **Speicherort** festlegen.  
   ![Name und Pfad](images/ova/hyperv/hyperv-schritt2.png)

3. **Generation wählen**  
   **Generation 1** auswählen. OpenCCU unterstützt unter Hyper‑V **kein UEFI‑Boot** (Gen 2).  
   ![Generation](images/ova/hyperv/hyperv-schritt3.png)

4. **Arbeitsspeicher & Netzwerk**  
   Im Assistenten den gewünschten **Arbeitsspeicher** (z. B. 1024–2048 MB) und den passenden **virtuellen Switch** (externes/bridged Netzwerk) wählen.

5. **Virtuelle Festplatte zuordnen**  
   **Vorhandene virtuelle Festplatte verwenden** und den Pfad zur **VHD/VHDX** angeben.  
   ![VHD wählen](images/ova/hyperv/hyperv-schritt4.png)

6. **VM speichern & Datenträger vergrößern**  
   Nach dem Anlegen im Hyper‑V‑Manager die VM markieren → **Einstellungen…** → **Festplatte** → **Bearbeiten…** und **Erweitern** wählen. Eine ausreichende Größe festlegen (**empfohlen ≥ 16 GB**).  
   ![VHD bearbeiten](images/ova/hyperv/hyperv-schritt5.png)  
   ![VHD Größe](images/ova/hyperv/hyperv-schritt6.png)

   > **Wichtig:** Ohne Vergrößerung kann OpenCCU **nicht korrekt starten** (Fehlermeldungen wegen zu wenig Speicherplatz).

7. **Erster Start / Diagnose**  
   Die VM starten. In der Konsolenanzeige sieht man unter Umständen nur einen **blinkenden Cursor**. Mit **`ALT` + `F2`** lassen sich zusätzliche Boot‑Infos einblenden, um ggf. Fehler zu identifizieren.

## Updates

Updates werden wie gewohnt **[über die WebUI](Administration#firmware-updateupgrade)** durchgeführt. Verwende hierfür die passende **`*-ova.zip`** aus dem **[Releases‑Bereich](https://github.com/OpenCCU/OpenCCU/releases)** und folge der verlinkten Update‑Anleitung.
