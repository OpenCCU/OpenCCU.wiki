<img src="images/rpi/rpi-schritt0.png" width="250px" align="right">

Wenn du eigene **Raspberry‑Pi**‑basierte Hardware für den Betrieb von **OpenCCU** verwenden möchtest, kannst du die **Grundinstallation** wie folgt durchführen.

## Installation

1. **Raspberry Pi Imager installieren**  
   Bevor OpenCCU auf eine **microSD‑Karte** geschrieben werden kann, den aktuellen *Raspberry Pi Imager* für das verwendete Betriebssystem installieren:  
   <https://github.com/raspberrypi/rpi-imager/releases/latest>  
   ![](images/rpi/rpi-schritt1.png)

2. **OpenCCU im Imager auswählen**  
   Nach dem Start des Imagers über **„OS WÄHLEN“** das Menü öffnen und zu **„Other specific‑purpose OS → Home assistants and home automation“** navigieren. Dort **„OpenCCU“** auswählen.  
   ![](images/rpi/rpi-schritt2.png)

3. **Passendes Raspberry‑Pi‑Image wählen**  
   Unter **„OpenCCU“** das **zum eingesetzten Raspberry‑Pi‑Modell** passende Image auswählen (z. B. RPi 3/4/5).  
   ![](images/rpi/rpi-schritt3.png)

4. **Installationsmedium auswählen**  
   Die **microSD‑Karte** per Kartenleser mit dem Rechner verbinden und im Imager unter **„SD‑Karte“** auswählen.  
   ![](images/rpi/rpi-schritt4.png)

5. **Image schreiben**  
   Mit **„SCHREIBEN“** das ausgewählte Image auf die Karte schreiben (alle Daten auf der Karte werden gelöscht).  
   ![](images/rpi/rpi-schritt5.png)

6. **microSD‑Karte einsetzen**  
   Die vorbereitete Karte in den **microSD‑Kartenslot** des Raspberry Pi einsetzen.

7. **Funkmodul anschließen**  
   Je nach Hardware entweder das **`RPI‑RF‑MOD`** (oder `HM‑MOD‑RPI‑PCB`) **auf den GPIO‑Header** stecken **oder** ein **USB‑Funkmodul** (z. B. **`HmIP‑RFUSB`**, **`HB‑RF‑USB`/`‑2`**) verbinden. Gehäuse anschließend schließen.

8. **In Betrieb nehmen**  
   Den Raspberry Pi per **Ethernet‑Kabel** mit dem lokalen Netzwerk verbinden und die **Stromversorgung** anschließen.

9. **Startvorgang beobachten**  
   Der Raspberry Pi startet automatisch. Die **Status‑LEDs** signalisieren den Bootvorgang; der **erste Start** kann **etwas länger** dauern.

10. **Startvorgang beendet**  
    Sobald die Status‑LEDs ein **stabiles** Verhalten anzeigen und der Pi im Netzwerk erscheint, ist das System betriebsbereit.

11. **Mit der WebUI verbinden**  
    Im Browser **`http://openccu/`** aufrufen (alternativ die per DHCP vergebene IP‑Adresse verwenden), um die **OpenCCU‑WebUI** zu öffnen und mit der HomeMatic‑/Homematic‑IP‑Konfiguration zu beginnen.
