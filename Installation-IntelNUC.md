<img src="images/nuc/nuc-schritt0.png" width="250px" align="right">

Möchte man RaspberryMatic auf vollwertiger, performanter x86 Hardware einsetzen und hat ggf. für den Betrieb noch ein "intel NUC" System übrig, dann kann man mit der folgenden Anleitung dieses direkt auf einer internen SSD bzw. Festplatte wie folgt installieren.

#### intelNUC Systeme:

* 11.Gen intelNUC (Panther Canyon): [NUC11xAKix](https://www.intel.de/content/www/de/de/products/details/nuc/kits.html)
* 10.Gen intelNUC (Comet Lake): [NUC10i3FNK/NUC10i3FNH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc10i3fnk.html)
* 8.Gen intelNUC (Coffee Lake): [NUC8i3BEK/NUC8i3BEH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc8i3bek.html)
* 7.Gen intelNUC (Kaby Lake): [NUC7i3BNK/NUC7i3BNH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc7i3bnk.html)
* 6.Gen intelNUC (Skylake): [NUC6i3SYB/NUC6i5SYB](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc6i3syk.html),  [NUC6CAYH](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/kits/nuc6cayh.html)
* 5.Gen intelNUC (Broadwell): [NUC5i3RYB/NUC5i5RYB](http://www.intel.de/content/www/us/en/nuc/nuc-kit-nuc5i3ryk.html)
* 4.Gen intelNUC (Haswell): [D34010WYB/D54250WYB](http://www.intel.de/content/www/us/en/nuc/nuc-kit-d34010wykh-board-d34010wyb.html)
* 3.Gen intelNUC (Atom): [DE3815TYBE](http://www.intel.de/content/www/us/en/nuc/nuc-kit-de3815tykhe-board-de3815tybe.html)
* 2.Gen intelNUC (Ivy Bridge): [D33217GK](http://www.intel.com/content/www/us/en/support/boards-and-kits/intel-nuc-boards/intel-nuc-board-d33217gk.html)
* 1.Gen intelNUC (Sandy Bridge): [DCP847SKE](http://www.intel.de/content/www/us/en/nuc/nuc-kit-dccp847dye-board-dcp847ske.html)

#### Installationsanleitung:

1. Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste Version für die intelNUC-Hardware als `RaspberryMatic-X.XX.XX.YYYYMMDD-intelnuc.zip` Archiv herunterladen.
2. **Die .zip-Datei entpacken:** Im Folgenden sollte man die `*.zip` Datei dann entsprechend entpacken damit man eine `*.img` Datei erhält die man dann im Folgenden nutzt.
3. **.img Datei via "Etcher" auf USB Stick flashen:** Danach sollte man dann mittels eines Imaging/Flash-Tools wie "[Etcher](https://www.balena.io/etcher/)" die `*.img` Datei auf einen temporären USB-Stick (Mindestgröße 2GB) flashen/kopieren lassen.
4. **Von USB-Stick boot:** Nach Anschliessen des USB Sticks sollte man nach dem Anschalten des intelNUC die F10 Taste gedrückt halten und dort dann auszuwählen das man vom angeschlossenen USB-Stick direkt booten möchte.
6. **Via WebUI in CCU-Recovery System umbooten:** Wenn im Folgenden dann der intelNUC erfolgreich hochgefahren ist und man die WebUI über die am Monitor angezeigte IP-Adresse erreichen kann sollte man unmittelbar in das CCU-Recovery System umbooten (`Einstellungen -> Zentralen-Wartung -> Neustart im Recovery Modus`).
7. **System clonen:** Sobald das System dann in den CCU-Recovery Modus gewechselt hat sollte man sich mit dem Webbrowser mit der Recovery-WebUI verbinden (http://homematic-raspi/) und dort dann `Clone System `auswählen: ![](images/nuc/nuc-schritt1.png)
8. **Zielgerät auswählen:** Im Untermenü sollte man dann in der dort angezeigten Drop-Down-Liste alle zusätzlich angeschlossenen (internen) Geräte angezeigt bekommen auf die man das aktuell auf dem USB Stick befindliche System clonen lassen kann. Hier sollte man also das Zielgerät entsprechend auswählen: ![](images/nuc/nuc-schritt2.png)
9. **Kopiervorgang durchführen:** Nach starten des Cloning-Prozesses sollte man warten bis dieser wie folgt abgeschlossen ist: ![](images/nuc/nuc-schritt3.png)
10. **Das erste mal starten:** Nach Beendigung des Kopiervorganges sollte man dann den intelNUC abschalten, den USB-Stick herausziehen und dann nur mit dem angeschlossenen (ggf. internen) Zielgerät starten. Danach sollte dann x86-RaspberryMatic hoffentlich wie gewohnt hochfahren und wenn man ein USB angeschlossenes Funkmodul (ggf. via HB-RF-USB) auch bereits angeschlossen hat sollte auch dieses korrekt funktionieren und die WebUI nach dem Startvorgang unter http://homematic-raspi/) für die weitere Konfiguration erreichbar sein.