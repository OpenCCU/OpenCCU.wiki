<img src="images/rpi/rpi-schritt0.png" width="250px" align="right">

Möchte man eigene RaspberryPi-basierte Hardware für den Betrieb von RaspberryMatic einsetzen, so kann man die Grundinstallation hiervon wie folgt vornehmen:

## Installation

1. **Raspberry Pi Imager installation**: Bevor man RaspberryMatic auf eine microSD Karte für einen RaspberryPi installieren kann, sollte man erst den sogenannten *Raspberry Pi Imager* in der jeweils aktuellsten Version auf seinem jeweiligen Arbeitsbetriebssystem installieren: https://github.com/raspberrypi/rpi-imager/releases/latest
   ![](images/rpi/rpi-schritt1.png)
2. **RaspberryMatic Version auswählen**: Hat man den "Raspberry Pi Imager" installiert kann man via `OS WÄHLEN` ein Menü aufgehen lassen bei dem man via `Other specific-purpose OS` -> `Home assistants and home automation` in die richtige Rubrik durchhangeln sollte bis dort "RaspberryMatic" ausgewählt werden kann: ![](images/rpi/rpi-schritt2.png)
3. **Hardware auswählen**: Unterhalb von "RasbperryMatic" wählt man dann das Image aus, welches für das einzusetzende RaspberryPi Modell installiert werden soll: ![](images/rpi/rpi-schritt3.png)
4. **Installationsmedium auswählen**: Im nächsten Schritt verbindet man die microSD Karte nun mit einem entsprechenden Adapter mit seinem Rechner und wählt diese dann daraufhin unter `SD-Karte` im Imager aus: ![](images/rpi/rpi-schritt4.png)
5. **SD-Karte schreiben lassen**: Sind diese Vorbereitungen umgesetzt kann man durch drücken auf `SCHREIBEN` dafür sorgen das alle Daten auf der microSD Karte gelöscht werden und das entsprechend ausgewählte Image auf diese Karte dann geschrieben wird: ![](images/rpi/rpi-schritt5.png)
6. **WiFi Zugang hinterlegen** (nur bei Raspberry Pi Zero nötig), so wie [hier](https://github.com/jens-maus/RaspberryMatic/wiki/Experten-Features#wlanwifi-nutzung) beschrieben.
7. **SD-Karte in Pi installieren**: Die nunmehr vorbereitete microSD-Karte kann nun in den RaspberryPi vorgesehenen microSD Kartenslot installiert werden.
8. **Funkmodul installieren**: Nach Zusammenlöten eines geeigneten HomeMatic-Funkmodules kann dieses nun auf den GPIO-Bus des RaspberryPi gesteckt werden bzw. via USB angeschlossen werden und das Gehäuse entsprechend geschlossen.
9. **In Betrieb nehmen**: Danach kann der RaspberryPi an das lokale Netzwerk via Netzwerkkabel angeschlossen werden und das dafür vorgesehene Steckernetzteil an den Stromanschluss des Funkmodules bzw. den RaspberryPi angeschlossen und mit dem Stromnetz verbunden werden.
10. **Startvorgang beobachten**: Danach startet der RaspberryPi automatisch und die rote LED auf der RaspberryPi Platine sollte in regelmäßigen Abständen zu blinken beginnen um das Hochfahren zu signalisieren.
11. **Startvorgang beendet**: Sobald die grüne LED an der Stirnseite des RaspberryPi in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
12. **Mit der WebUI verbinden**: Nun kann mittels Eingabe der URL https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden und mit der HomeMatic Konfiguration begonnen werden.
