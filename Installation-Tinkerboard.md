Bei Verwendung eines **ASUS Tinker Board** als Hardwareplattform für **OpenCCU** kannst du sowohl das ursprüngliche **„Tinker Board“** als auch das neuere **„Tinker Board S“** (mit **integrierter eMMC**) einsetzen. Die Grundinstallation unterscheidet sich nur in wenigen Punkten und erfolgt wie folgt:

1. **Release herunterladen**  
   Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die zur eingesetzten Tinker-Board-Variante passende Datei **`OpenCCU-X.XX.XX.YYYYMMDD-tinkerboard.zip`** laden.

2. **ZIP entpacken**  
   Das Archiv mit einem geeigneten Tool entpacken; danach steht eine **`*.img`**-Datei bereit.

3. **Tinker Board S verbinden (nur bei eMMC-Modell)**  
   Beim **Tinker Board S** das Board per **Micro-USB-zu-USB-Kabel** mit dem Rechner verbinden, auf dem sich die entpackte Image-Datei befindet.

4. **Image flashen**  
   Die **`*.img`** mit einem Imaging-Tool wie **[Etcher](https://www.balena.io/etcher/)** auf eine **microSD-Karte** **oder** (beim Tinker Board S) direkt auf die **interne eMMC** schreiben.

5. **Speichermedium einsetzen**  
   Gegebenenfalls die **microSD-Karte** in das Tinker Board einsetzen (beim **Tinker Board S** nicht erforderlich, wenn auf eMMC geflasht wurde).

6. **Funkmodul anschließen**  
   Ein passendes Funkmodul **zusammenlöten** und entweder **auf den GPIO-Header stecken** (z. B. `RPI-RF-MOD`, `HM-MOD-RPI-PCB`) **oder per USB verbinden** (z. B. `HmIP-RFUSB`, `HB-RF-USB`, `HB-RF-USB-2`). Anschließend das Gehäuse schließen.

7. **In Betrieb nehmen**  
   Das Tinker Board **mit dem Netzwerk verbinden** (empfohlen: **Ethernet/LAN**) und das **Steckernetzteil** anschließen.

8. **Bootvorgang beobachten**  
   Das Board startet automatisch. Die **rote LED** blinkt in regelmäßigen Abständen und signalisiert das Hochfahren.

9. **System bereit**  
   Sobald die **grüne LED** regelmäßig blinkt, ist das System ordnungsgemäß hochgefahren.

10. **WebUI aufrufen**  
    Im Browser **`http://openccu/`** öffnen (alternativ die vom DHCP-Server vergebene **IP-Adresse** verwenden), um die **OpenCCU-WebUI** zu erreichen.
