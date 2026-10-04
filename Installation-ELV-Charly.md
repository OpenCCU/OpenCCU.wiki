<img src="images/elv/elv-schritt0.png" width="250px" align="right">

Setzt man den von ELV vertriebenen **„ELV-Charly“** CCU-Selbstbausatz – bestehend aus **Raspberry Pi 3**, **Funkmodul** und **Gehäuse** – ein, erfolgt die **Erstinstallation von OpenCCU** wie folgt:

## Installation

1. **Raspberry Pi Imager installieren**  
   Bevor OpenCCU auf eine **microSD-Karte** geschrieben werden kann, den aktuellen *Raspberry Pi Imager* für das verwendete Betriebssystem installieren:  
   <https://github.com/raspberrypi/rpi-imager/releases/latest>  
   ![](images/rpi/rpi-schritt1.png)

2. **OpenCCU auswählen**  
   Nach dem Start des Imagers über **„OS WÄHLEN“** das Menü öffnen und zu **„Other specific-purpose OS → Home assistants and home automation“** navigieren. Dort **„OpenCCU“** auswählen.  
   ![](images/rpi/rpi-schritt2.png)

3. **Passende Hardware wählen**  
   Unter **„OpenCCU“** das zum **ELV-Charly (Raspberry Pi 3)** passende Image auswählen (RPi3).  
   ![](images/rpi/rpi-schritt3.png)

4. **Installationsmedium auswählen**  
   Die **microSD-Karte** per Kartenleser mit dem Rechner verbinden und im Imager unter **„SD-Karte“** auswählen.  
   ![](images/rpi/rpi-schritt4.png)

5. **Image schreiben**  
   Mit **„SCHREIBEN“** das ausgewählte Image auf die Karte schreiben (alle Daten auf der Karte werden gelöscht).  
   ![](images/rpi/rpi-schritt5.png)

6. **microSD-Karte einsetzen**  
   Die vorbereitete Karte in den für den ELV-Charly vorgesehenen microSD-Kartenslot einsetzen.

7. **Funkmodul montieren**  
   Nach dem Zusammenlöten das Funkmodul **`RPI-RF-MOD`** auf den GPIO-Header stecken und das Gehäuse schließen.

8. **In Betrieb nehmen**  
   Den ELV-Charly per **Netzwerkkabel** mit dem lokalen Netzwerk verbinden und das **Steckernetzteil** am Funkmodul anschließen.

9. **Startvorgang beobachten**  
   Der ELV-Charly startet automatisch. Die **rote LED** an der Stirnseite sowie die **gelbe LED** auf der Oberseite blinken in regelmäßigen Abständen und signalisieren das Hochfahren.

10. **Startvorgang beendet**  
    Sobald die **grüne LED** an der Stirnseite in regelmäßiger Frequenz blinkt, ist das System ordnungsgemäß hochgefahren.

11. **Mit der WebUI verbinden**  
    Im Browser **`http://openccu/`** aufrufen (alternativ die per DHCP vergebene IP-Adresse verwenden), um die **OpenCCU-WebUI** zu öffnen und mit der HomeMatic-Konfiguration zu beginnen.
