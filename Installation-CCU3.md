Um RaspberryMatic auf der von eQ3/ELV vertriebenen "CCU3" Kompletthardware in Betrieb zu nehmen muss wie folgt vorgegangen werden. Es muss dabei darauf geachtet werden, dass die Grundversion der Firmware (3.X.Y) der CCU3 zum Zeitpunkt der Umstellung die gleiche oder eine frühere ist, da sich ansonsten Backups nicht mehr einspielen lassen:

1. In die WebUI der bereits gestarteten CCU3 einloggen.
2. Sicherstellen das man vor dem Upgrade auf RaspberryMatic ein entsprechendes Konfigurationsbackup durchgeführt hat. Dazu sollte man in der WebUI unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` mittels Klick auf "Backup erstellen" ein entsprechende Backup erstellt und automatisch als `*.sbk` Datei heruntergeladen haben.
2. Danach unter [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) die aktuellste RaspberryMatic Version als `RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz` Archiv für die CCU3 herunterladen.
3. Unter `Einstellungen -> Systemsteuerung -> Zentralen-Wartung` die heruntergeladene `*.tgz` Datei wie ein standardmäßiges Firmware-Update unter `Choose File` auswählen und dann das Update via `Hochladen` starten.
4. Nach dem Upload der `*.tgz` Datei sollte man die darauffolgenden Lizenzbedingungen akzeptieren und das Upgrade erneut quittieren.
5. Danach sollte die CCU3 automatisch neu starten und mittels Blinken der magentafarbigen LED anzeigen das das Upgrade eingespielt wird.
6. Danach startet die CCU3 dann automatisch erneut und die gelbe LED blinkt wieder zum signalisieren des normalen Hochfahrens der CCU3.
7. Danach kann dann wie vorher der bereits eingesetzt Webbrowser dazu verwendet werden sich mit der WebUI zu verbinden. Man sollte dann jedoch links oben ein RaspberryMatic Logo wiederfinden welches darauf hindeutet, dass es korrekt installiert wurde.

Sollte man im späteren Verlauf wieder auf die offizielle CCU3 Firmware von der Firma eQ3 zurückgehen wollen muss man wie im Abschnitt [Desinstallation](Deinstallation#ccu3-hardware) entsprechend vorgehen.