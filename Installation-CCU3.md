<img src="images/ccu3/ccu3-schritt0.png" width="250px" align="right">

Um RaspberryMatic auf der von eQ3/ELV vertriebenen [CCU3 Kompletthardware](https://de.elv.com/smart-home-zentrale-ccu3-inklusive-aio-creator-neo-lizenz-ccu-plugin-151965) in Betrieb zu nehmen muss wie folgt vorgegangen werden. 

***Bitte beachten:***

Vor der Installation auf einer CCU3 muss man sicherstellen, das zur Zeit der Umstellung der Firmware auf RaspberryMatic die Grundversion (3.x.y) der momentan genutzten originalen CCU3 Firmware kleiner oder gleich ist mit der RaspberryMatic Version (3.x.y.YYYYMMDD) auf die man umstellen möchte. Ansonsten kann es dazu kommen, das das erstellte CCU3 Backup sich nicht unter RaspberryMatic einspielen lässt. Stellen Sie also bitte sicher, dass sie die CCU3 Vor Umstellung zuerst auf die jeweils aktuellste CCU3 Firmware aktualisiert haben.

## Installation

1. **In CCU3 einloggen**: In die WebUI der CCU3 einloggen:
2. **System-Backup erstellen**: Sicherstellen das man ein aktuelles Systembackup seiner CCU3 frisch durchführt. Dazu sollte man in der WebUI unter `Einstellungen -> Systemsteuerung -> Sicherheit` mittels Klick auf "Backup erstellen" ein Backup erstellen und warten bis die `*.sbk` Datei heruntergeladen wurde:
3. **Aktuelle RaspberryMatic Version herunterladen**: Unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die jeweils zur momentanen CCU3 Version passenden RaspberryMatic Version als `RaspberryMatic-3.x.y.YYYYMMDD-ccu3.tgz` Archiv für den Umstieg herunterladen:
4. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein standardmäßiges Firmware-Update unter `Choose File` auswählen und dann das Update via `Hochladen` starten.
5. Nach dem Upload der `*.tgz` Datei sollte man die darauffolgenden Lizenzbedingungen akzeptieren und das Upgrade quittieren.
6. Nun sollte die CCU3 automatisch neu starten und mittels Blinken der magentafarbigen LED anzeigen, das das Upgrade eingespielt wird.
7. Danach startet die CCU3 automatisch erneut und die gelbe LED blinkt wieder zum signalisieren des normalen Hochfahrens.
8. Ist dies abgeschlossen, kann dann wie gewohnt den bereits eingesetztem Webbrowser dazu verwendet werden sich mit der WebUI zu verbinden. Man sollte dann jedoch links oben ein RaspberryMatic Logo wiederfinden welches darauf hindeutet, dass es korrekt installiert wurde.
9. Nun geht man auf `Systemsteuerung -> Sicherheit -> System-Reset` und führt einen Werksreset durch. Dieser ist notwendig und wird dazu führen, das die Nutzerpartition automatisch auf die maximale Größe der SD-Karte vergrößert wird.
10. Nach dem erfolgten Werksreset erneut in die WebUI einloggen und dann unter `Systemsteuerung -> Sicherheit -> Backup einspielen` das vorher unter Punkt 2 erstellte Backup zurückspielen lassen.
11. Danach sollte die CCU3 dann mit dem installierten RaspberryMatic normal hochfahren und wie gewohnt als CCU nutzbar sein.

Sollte man ggf. wieder auf die offizielle CCU3 Firmware der Firma eQ3 zurückgehen wollen, muss man wie im Abschnitt [Deinstallation](Deinstallation#ccu3-hardware) entsprechend vorgehen.