<img src="images/nuc/nuc-schritt0.png" width="250px" align="right">

Wenn du **OpenCCU** auf performanter **x86-Hardware** betreiben möchtest und z. B. einen **Intel NUC** zur Verfügung hast, kannst du OpenCCU wie folgt **direkt auf einer internen SSD/Festplatte** installieren.

## Installationsschritte

1. **Release herunterladen**  
   Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die aktuelle generic-x86_64 Variante als Archiv **`OpenCCU-X.XX.XX.YYYYMMDD-generic-x86_64.zip`** laden.

2. **ZIP entpacken**  
   Das `*.zip` entpacken, sodass eine **`*.img`**-Datei zur Verfügung steht.

3. **Image auf USB-Stick schreiben**  
   Die `*.img` mit einem Imaging-Tool wie **[Etcher](https://www.balena.io/etcher/)** auf einen **temporären USB-Stick** (mind. 2 GB) flashen.

4. **Vom USB-Stick booten**  
   USB-Stick am NUC anstecken, beim Einschalten **`F10`** drücken und im **Bootmenü** den USB-Stick auswählen.

5. **In den Recovery-Modus wechseln**  
   Nach dem ersten Start über die auf dem Monitor angezeigte IP-Adresse die WebUI öffnen und unter  
   **Einstellungen → Systemsteuerung → Zentralen-Wartung → Neustart im Recovery-Modus** wechseln.

6. **Recovery-WebUI öffnen & „Clone System“**  
   Im Browser **`http://homematic-raspi/`** aufrufen und **„Clone System“** auswählen.  
   ![](images/nuc/nuc-schritt1.png)

7. **Zielgerät wählen**  
   Im Drop-down alle erkannten **internen Datenträger** stehen zur Auswahl. Das **Zielgerät** auswählen, auf das das USB-System **geklont** werden soll.  
   ![](images/nuc/nuc-schritt2.png)

8. **Kopiervorgang durchführen**  
   Den **Cloning-Prozess** starten und **vollständig abwarten**, bis die Erfolgsmeldung erscheint.  
   ![](images/nuc/nuc-schritt3.png)

9. **Erststart von interner SSD/Festplatte**  
   Den NUC **herunterfahren**, den **USB-Stick entfernen** und das System **nur mit dem Ziel-Datenträger** starten.

10. **WebUI aufrufen & Funkmodul prüfen**  
    OpenCCU sollte nun normal hochfahren. Die WebUI ist unter **`http://openccu/`** (oder der per DHCP vergebenen IP) erreichbar. Wenn ein **USB-Funkmodul** (z. B. via **HB-RF-USB / HB-RF-USB-2**) angeschlossen ist, sollte es direkt erkannt werden.
