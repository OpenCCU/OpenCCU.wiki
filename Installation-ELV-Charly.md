Setzt man das von ELV vertriebene "ELV-Charly" CCU Selbstbauset – bestehend aus einem RaspberryPi3 + Funkmodul + Gehäuse – ein, muss man für die initiale Installation von RaspberryMatic wie folgt vorgehen:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die RaspberryPi3 Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-rpi3.zip` Archiv herunterladen.
2. Das Archiv mittels geeigneter Archivierungstools entpacken bzw. mit einem Doppelklick auf das Archiv alle darin beinhalteten Dateien extrahieren lassen.
3. Die im Archiv beinhaltete `*.img` Datei mittels Imagingtools wie "[Etcher](https://www.balena.io/etcher/)" auf die mitgelieferte microSD-Karte flashen/kopieren lassen.
4. Die microSD-Karte in den RaspberryPi vorgesehenen microSD Kartenslot schieben.
5. Nach zusammenlöten des Funkmodules (RPI-RF-MOD) dieses auf den GPIO Bus des RaspberryPi stecken und das Gehäuse schließen.
6. Danach das dafür vorgesehenen Hohlsteckernetzteil an den Stromanschluss des Funkmodules anschliessen und und mit dem Stromnetz verbinden.
7. Danach startet der ELV-Charly dann automatisch und die gelbe LED blinkt zum signalisieren des normalen Hochfahrens.
8. Sobald die LED oben auf dem Gehäuse konstant blau leuchtet und die grüne LED an der Stirnseite des Gehäuses in regelmäßiger Frequenz blinkt ist das System ordnungsgemäß hochgefahren.
9. Nun kann mittels Eingabe der Zeichenkette – https://homematic-raspi/ – in einem geeignetem Webbrowser auf die WebUI von RaspberryMatic zugegriffen werden.