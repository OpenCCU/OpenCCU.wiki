# Installation — QNAP VirtualizationStation
<img src="images/ova/qnap/qnap-schritt0.png" width="250px" align="right">

Wenn dein QNAP‑NAS das Zusatzpaket **VirtualizationStation** unterstützt, kannst du damit eine **virtuelle OpenCCU** komfortabel bereitstellen. Die folgende Schritt‑für‑Schritt‑Anleitung führt durch die **Grundinstallation**.

> **Hinweis:** Für die **Erstinstallation** auf QNAP wird die **`*.ova`** benötigt. Die **`*.zip`** ist ausschließlich für **spätere WebUI‑Updates** der bereits installierten VM gedacht.

---

## Schritt‑für‑Schritt

1. **Download**  
   Lade die aktuelle **`*.ova`** unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.  
   *Die `*.zip` wird erst für spätere Updates benötigt.*

2. **VM importieren**  
   Melde dich im QNAP‑Webinterface an, öffne **VirtualizationStation** und klicke rechts oben auf **„VM importieren“**.  
   ![](images/ova/qnap/qnap-schritt1.png)

3. **Importmethode wählen**  
   Wähle **„Eine Datei vom PC hochladen“** und klicke auf **„Durchsuchen“**, um die zuvor geladene **`*.ova`** auszuwählen.  
   ![](images/ova/qnap/qnap-schritt2.png)

4. **Speicherort festlegen**  
   Wähle das **Ziel‑Speichervolumen** für die neue VM.  
   ![](images/ova/qnap/qnap-schritt3.png)

5. **Autostart vorerst deaktivieren**  
   Öffne **„Erweiterte Einstellungen“** und **deaktiviere den automatischen Start** nach dem Import. (Vor dem ersten Start sind noch Anpassungen nötig.)  
   ![](images/ova/qnap/qnap-schritt4.png)

6. **Import starten**  
   Starte den Import und warte im Hauptfenster, bis der Vorgang abgeschlossen ist.  
   ![](images/ova/qnap/qnap-schritt5.png)

7. **Virtuelle Festplatte vergrößern**  
   Vor dem ersten Start die **virtuelle Disk** vergrößern (empfohlen **≥ 16 GB**), damit `/usr/local` ausreichend Platz hat.  
   ![](images/ova/qnap/qnap-schritt6.png)

8. **Grafikausgabe einstellen**  
   Unter **„Video“** als Adapter **„VMVGA“** auswählen, damit die Konsolenausgabe korrekt funktioniert.

9. **USB‑Passthrough konfigurieren** (falls ein USB‑Funkmodul genutzt wird)  
   Öffne **„USB → Gerät verbinden“** …  
   ![](images/ova/qnap/qnap-schritt7.png)

10. **USB‑Funkmodul zuweisen**  
    … und wähle dein **USB‑Funkmodul** aus, um es der VM zuzuordnen.  
    ![](images/ova/qnap/qnap-schritt8.png)

11. **Erststart**  
    Starte die VM. In der **virtuellen Konsole** solltest du den Bootvorgang sehen. Nach erfolgreichem Start meldet sich OpenCCU im Netzwerk; rufe anschließend die WebUI unter **`http://openccu/`** (oder über die vom DHCP vergebene **IP‑Adresse**) auf.
