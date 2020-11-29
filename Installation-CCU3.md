Um RaspberryMatic auf der von eQ3/ELV vertriebenen "CCU3" Kompletthardware in Betrieb zu nehmen muss wie folgt vorgegangen werden. 

***Bitte beachten:***

Vor der Installation auf einer CCU3 muss man sicherstellen, das zur Zeit der Umstellung der Firmware auf RaspberryMatic die Grundversion (3.x.y) der momentan genutzten originalen CCU3 Firmware kleiner oder gleich ist mit der RaspberryMatic Version (3.x.y.YYYYMMDD) die man vorhat zu installieren. Ansonsten kann es dazu kommen, das das erstellte CCU3 Backup sich im Laufe der Installation nicht unter RaspberryMatic zurückspielen lässt.

***Installationsschritte:***

1. In die WebUI der bereits gestarteten CCU3 einloggen.
2. Sicherstellen das man ein entsprechendes Konfigurationsbackup durchführt. Dazu sollte man in der WebUI unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` mittels Klick auf "Backup erstellen" ein entsprechende Backup erstellt und automatisch als `*.sbk` Datei heruntergeladen haben.
3. Danach unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste RaspberryMatic Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz` Archiv für die CCU3 herunterladen.
4. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein standardmäßiges Firmware-Update unter `Choose File` auswählen und dann das Update via `Hochladen` starten.
5. Nach dem Upload der `*.tgz` Datei sollte man die darauffolgenden Lizenzbedingungen akzeptieren und das Upgrade erneut quittieren.
6. Danach sollte die CCU3 automatisch neu starten und mittels Blinken der magentafarbigen LED anzeigen das das Upgrade eingespielt wird.
7. Danach startet die CCU3 dann automatisch erneut und die gelbe LED blinkt wieder zum signalisieren des normalen Hochfahrens der CCU3.
8. Danach kann dann wie vorher der bereits eingesetzte Webbrowser dazu verwendet werden sich mit der WebUI zu verbinden. Man sollte dann jedoch links oben ein RaspberryMatic Logo wiederfinden welches darauf hindeutet, dass es korrekt installiert wurde.
9. Nun geht man auf `Systemsteuerung -> Sicherheit -> System-Reset` Und führt so ein Werksreset durch. Dieser wird dann dazu führen, das die Nutzerpartition automatisch auf die maximale Größe vergrößert wird.
10. Nach dem Werksreset erneut in die WebUI einloggen und dann unter `Systemsteuerung -> Zentralen-Wartung -> Backup einspielen` das vorher unter Punkt 2 erstellte Backup wieder einspielen lassen.
11. Danach sollte die CCU3 dann mit dem installierten RaspberryMatic normal hochfahren und nutzbar sein 

Sollte man im späteren Verlauf wieder auf die offizielle CCU3 Firmware von der Firma eQ3 zurückgehen wollen muss man wie im Abschnitt [Deinstallation](Deinstallation#ccu3-hardware) entsprechend vorgehen.