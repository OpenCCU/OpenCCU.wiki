Möchte man eigene RaspberryPi-basierte Hardware für den Betrieb von RaspberryMatic einsetzen, so kann man die grundsätzliche Installation und Betrieb wie folgt vornehmen:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die eingesetzte RaspberryPi-Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-rpiZ.zip` Archiv herunterladen. Hierbei beachten, das es für die verschiedene RaspberryPi Hardware-Generationen auch verschiedene Download-Archive gibt die genutzt werden müssen.
2. Das Archiv mittels geeigneter Archivierungstools entpacken bzw. mit einem Doppelklick auf das Archiv alle darin beinhalteten Dateien extrahieren lassen.
3. Die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "[Etcher](https://www.balena.io/etcher/)" auf eine freie microSD-Karte flashen/kopieren lassen.
4. Die microSD-Karte in den RaspberryPi vorgesehenen microSD Kartenslot schieben.
5. Nach zusammenlöten eines geeigneten Funkmodules dieses auf den GPIO Bus des RaspberryPi stecken bzw. via USB anschliessen und das Gehäuse schließen.
6. Danach das dafür vorgesehene Steckernetzteil an den Stromanschluss des Funkmodules bzw. den RaspberryPi anschliessen und mit dem Stromnetz verbinden.
7. Danach startet der RaspberryPi dann automatisch und die rote LED des RaspberryPi sollte in regelmäßigen Abständen blinken um das Hochfahren zu signalisieren.
8. Sobald die grüne LED an der Stirnseite des RaspberryPi in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
9. Nun kann mittels Eingabe der Zeichenkette – https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden.