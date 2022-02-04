Möchte man eigene RaspberryPi-basierte Hardware für den Betrieb von RaspberryMatic einsetzen, so kann man die Grundinstallation hiervon wie folgt vornehmen:

1. **Raspberry Pi Imager installation**: Bevor man RaspberryMatic auf eine microSD Karte für einen RaspberryPi installieren kann, sollte man erst den sogenannten *Raspberry Pi Imager* in der jeweils aktuellsten Version auf seinem jeweiligen Arbeitsbetriebssystem installieren: https://www.raspberrypi.com/software/
   ![](images/rpi/rpi-schritt1.png)
2. **RaspberryMatic Version auswählen**: Hat man den "Raspberry Pi Imager" installiert kann man via `OS WÄHLEN` ein Menü aufgehen lassen bei dem man via `Other specific-purpose OS` -> `Home assistants and home automation` in die richtige Rubrik durchhangeln sollte bis dort "RaspberryMatic" ausgewählt werden kann: ![](images/rpi/rpi-schritt2.png)
3. **Hardware auswählen**: Unterhalb von "RasbperryMatic" wählt man dann das Paket aus, welches für das einzusetzende RaspberryPi Modell installiert werden soll: ![](images/rpi/rpi-schritt3.png)

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die eingesetzte RaspberryPi-Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-rpiZ.zip` Archiv herunterladen. Hierbei beachten, das es für die verschiedene RaspberryPi Hardware-Generationen auch verschiedene Download-Archive gibt die genutzt werden müssen.
2. Die `*.zip` Archivdatei mittels Imagingtools wie "[Etcher](https://www.balena.io/etcher/)" auf eine freie microSD-Karte flashen/kopieren lassen. Bei Problemen muss eventuell das Archiv mittels geeigneter Archivierungstools vorher entpackt bzw. mit einem Doppelklick auf das Archiv alle darin beinhalteten Dateien extrahierte werden und für das Imagingtool nur die `*.img` Datei verwendet werden.
3. Die microSD-Karte in den RaspberryPi vorgesehenen microSD Kartenslot schieben.
4. Nach zusammenlöten eines geeigneten Funkmodules dieses auf den GPIO Bus des RaspberryPi stecken bzw. via USB anschliessen und das Gehäuse schließen.
5. Danach das dafür vorgesehene Steckernetzteil an den Stromanschluss des Funkmodules bzw. den RaspberryPi anschliessen und mit dem Stromnetz verbinden.
6. Danach startet der RaspberryPi dann automatisch und die rote LED des RaspberryPi sollte in regelmäßigen Abständen blinken um das Hochfahren zu signalisieren.
7. Sobald die grüne LED an der Stirnseite des RaspberryPi in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
8. Nun kann mittels Eingabe der Zeichenkette – https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden.