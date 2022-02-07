<img src="images/ccu3/ccu3-schritt0.png" width="250px" align="right">

Um RaspberryMatic auf der von eQ3/ELV vertriebenen [CCU3 Kompletthardware](https://de.elv.com/smart-home-zentrale-ccu3-inklusive-aio-creator-neo-lizenz-ccu-plugin-151965) in Betrieb zu nehmen muss wie folgt vorgegangen werden. 

***Bitte beachten:***

Vor der Installation auf einer CCU3 muss man sicherstellen, das zur Zeit der Umstellung der Firmware auf RaspberryMatic die Grundversion (3.x.y) der momentan genutzten originalen CCU3 Firmware kleiner oder gleich ist mit der RaspberryMatic Version (3.x.y.YYYYMMDD) auf die man umstellen möchte. Ansonsten kann es dazu kommen, das das erstellte CCU3 Backup sich nicht unter RaspberryMatic einspielen lässt. Stellen Sie also bitte sicher, dass sie die CCU3 Vor Umstellung zuerst auf die jeweils aktuellste CCU3 Firmware aktualisiert haben.

## Installation

1. **In CCU3 einloggen**: In die WebUI der CCU3 einloggen: ![](images/ccu3/ccu3-schritt1.png)
2. **System-Backup erstellen**: Sicherstellen das man ein aktuelles Systembackup seiner CCU3 frisch durchführt. Dazu sollte man in der WebUI unter `Einstellungen -> Systemsteuerung -> Sicherheit` mittels Klick auf "Backup erstellen" ein Backup erstellen und warten bis die `*.sbk` Datei heruntergeladen wurde: ![](images/ccu3/ccu3-schritt2.png)
3. **Aktuelle RaspberryMatic Version herunterladen**: Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die jeweils zur momentanen CCU3 Version passenden RaspberryMatic Version als `RaspberryMatic-3.x.y.YYYYMMDD-ccu3.tgz` Archiv für den Umstieg herunterladen:
   
   ![](images/ccu3/ccu3-schritt3.gif)
4. **Hochladen des RaspberryMatic-Upgrades**: Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene RaspberryMatic `*.tgz` Datei wie ein normales Firmware-Update unter `Choose File / Datei auswählen` auswählen und dann das Update via `Upload / Hochladen` hochladen: ![](images/ccu3/ccu3-schritt4.png)
5. **Lizenzbedingungen akzeptieren**: Nach dem Upload der `*.tgz` Datei sollte man die darauffolgenden (EULA) Lizenzbedingungen akzeptieren und damit das Upgrade quittieren: ![](images/ccu3/ccu3-schritt5.png)
6. **Firmware-Update abwarten**: Nun sollte die CCU3 automatisch neu starten und mittels Blinken der magentafarbigen LED signalisieren, dass das Upgrade durchgeführt wird. **WARNUNG:** Während dieser Phase darf man die CCU3 nicht stromlos machen und sollte die Beendigung des Upgrades geduldig abwarten! Dieses kann mitunter von wenigen Minuten bis zu einer Stunde dauern.
7. **CCU3 startet in RaspberryMatic**: Danach startet die CCU3 automatisch erneut und die gelbe LED blinkt wieder zum Signalisieren des normalen Hochfahrens.
8. **In RaspberryMatic WebUI einloggen**: Ist dies abgeschlossen, kann dann wie gewohnt den bereits eingesetztem Webbrowser dazu verwendet werden sich mit der WebUI zu verbinden. Man sollte dann jedoch links oben ein RaspberryMatic Logo wiederfinden welches darauf hindeutet, dass es korrekt installiert wurde: ![](images/ccu3/ccu3-schritt8.png)
9. **Notwendigen System-Reset durchführen**: Nun geht man auf `Systemsteuerung -> Sicherheit -> System-Reset` und führt einmalig einen kompletten Werksreset durch. Dieser ist **zwingend** notwendig und wird dazu führen, dass die Nutzerpartition (`/usr/local`) automatisch auf die maximale Größe der SD-Karte (die standardmäßig 8 GB groß sein sollte in einer CCU3) vergrößert wird: ![](images/ccu3/ccu3-schritt9.png)
10. **Backup einspielen**: Nach dem erfolgreichem Werksreset muss man sich erneut in die WebUI einloggen und dann unter `Systemsteuerung -> Sicherheit -> Backup einspielen` das vorher unter Punkt 2 erstellte `*.sbk`-Backup zurückspielen: ![](images/ccu3/ccu3-schritt10.png)
11. **Upgrade finalisieren**: Danach wird die CCU3 dann mit dem nunmehr korrekt installiertem RaspberryMatic hochfahren und ist gewohnt als CCU nutzbar.

## Deinstallation

Sollte man wieder auf die offizielle CCU3 Firmware zurückgehen wollen, muss man wie im Abschnitt [Deinstallation](Deinstallation#ccu3-hardware) entsprechend vorgehen.