<img src="images/nuc/nuc-schritt0.png" width="250px" align="right">

Wenn du **OpenCCU** auf performanter **x86‑Hardware** betreiben möchtest und z. B. einen **Intel NUC** zur Verfügung hast, kannst du OpenCCU wie folgt **direkt auf eine interne SSD/Festplatte** installieren.

## Unterstützte Intel NUC‑Modelle

- **11. Gen (Panther Canyon):** [NUC11xAKix](https://www.intel.de/content/www/de/de/products/details/nuc/kits.html)
- **10. Gen (Comet Lake):** [NUC10i3FNK / NUC10i3FNH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc10i3fnk.html)
- **8. Gen (Coffee Lake):** [NUC8i3BEK / NUC8i3BEH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc8i3bek.html)
- **7. Gen (Kaby Lake):** [NUC7i3BNK / NUC7i3BNH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc7i3bnk.html)
- **6. Gen (Skylake):** [NUC6i3SYB / NUC6i5SYB](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc6i3syk.html), [NUC6CAYH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc6cayh.html)
- **5. Gen (Broadwell):** [NUC5i3RYB / NUC5i5RYB](http://www.intel.de/content/www/us/en/nuc/nuc-kit-nuc5i3ryk.html)
- **4. Gen (Haswell):** [D34010WYB / D54250WYB](http://www.intel.de/content/www/us/en/nuc/nuc-kit-d34010wykh-board-d34010wyb.html)
- **3. Gen (Atom):** [DE3815TYBE](http://www.intel.de/content/www/us/en/nuc/nuc-kit-de3815tykhe-board-de3815tybe.html)
- **2. Gen (Ivy Bridge):** [D33217GK](http://www.intel.com/content/www/us/en/support/boards-and-kits/intel-nuc-boards/intel-nuc-board-d33217gk.html)
- **1. Gen (Sandy Bridge):** [DCP847SKE](http://www.intel.de/content/www/us/en/nuc/nuc-kit-dccp847dye-board-dcp847ske.html)

## Installationsschritte

1. **Release herunterladen**  
   Unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** die aktuelle NUC‑Variante als Archiv **`OpenCCU-X.XX.XX.YYYYMMDD-intelnuc.zip`** laden.

2. **ZIP entpacken**  
   Das `*.zip` entpacken, sodass eine **`*.img`**‑Datei zur Verfügung steht.

3. **Image auf USB‑Stick schreiben**  
   Die `*.img` mit einem Imaging‑Tool wie **[Etcher](https://www.balena.io/etcher/)** auf einen **temporären USB‑Stick** (mind. 2 GB) flashen.

4. **Vom USB‑Stick booten**  
   USB‑Stick am NUC anstecken, beim Einschalten **`F10`** drücken und im **Bootmenü** den USB‑Stick auswählen.

5. **In den Recovery‑Modus wechseln**  
   Nach dem ersten Start über die auf dem Monitor angezeigte IP‑Adresse die WebUI öffnen und unter  
   **Einstellungen → Systemsteuerung → Zentralen‑Wartung → Neustart im Recovery‑Modus** wechseln.

6. **Recovery‑WebUI öffnen & „Clone System“**  
   Im Browser **`http://homematic-raspi/`** aufrufen und **„Clone System“** auswählen.  
   ![](images/nuc/nuc-schritt1.png)

7. **Zielgerät wählen**  
   Im Drop‑down alle erkannten **internen Datenträger** stehen zur Auswahl. Das **Zielgerät** auswählen, auf das das USB‑System **geklont** werden soll.  
   ![](images/nuc/nuc-schritt2.png)

8. **Kopiervorgang durchführen**  
   Den **Cloning‑Prozess** starten und **vollständig abwarten**, bis die Erfolgsmeldung erscheint.  
   ![](images/nuc/nuc-schritt3.png)

9. **Erststart von interner SSD/Festplatte**  
   Den NUC **herunterfahren**, den **USB‑Stick entfernen** und das System **nur mit dem Ziel‑Datenträger** starten.

10. **WebUI aufrufen & Funkmodul prüfen**  
    OpenCCU sollte nun normal hochfahren. Die WebUI ist unter **`http://openccu/`** (oder der per DHCP vergebenen IP) erreichbar. Wenn ein **USB‑Funkmodul** (z. B. via **HB‑RF‑USB / HB‑RF‑USB‑2**) angeschlossen ist, sollte es direkt erkannt werden.
