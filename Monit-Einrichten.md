Auf dem Homematic User Treffen 2019 wurde das Tool Monit: Prozess-Überwachung/WatchDog von Jens Maus vorgestellt.

Um das Tool auf eurer Raspberrymatic zu aktivieren und dessen Webseite frei zu geben hier eine kleine Anleitung:

Als erstes müsst ihr euch auf der Raspberrymatic per ssh einloggen.

Dort erstellt ihr die Datei monit.cfg im Verzeichnis /usr/local/etc/.

Am einfachsten ruft ihr den Editor vi über `vi /usr/local/etc/monit.cfg` auf.

In diese Datei schreibt ihr folgenden Inhalt wenn ihr die htpasswd nutzen wollt:

`
>         set httpd
>                  port 2812
>                  allow 192.168.x.x/24 (Dein Netz oder eine/mehrere Host IP's)
>                  allow md5 /pfadt/zur/htpasswd-file
`

oder wenn ihr einen User angeben wollt:
`
>         set httpd
>                  port 2812
>                  allow 192.168.x.x/24 (Dein Netz oder eine/mehrere Host IP's)
>                 allow user:passwort (Wenn das Passwort Sonderzeichen enthält, muss es in "" gesetzt werden.
`

Nach speichern und beenden von vi kehr ihr zur Kommandozeile zurück.

Dort startet ihr den Monit Dienst über die Kommandozeile mit dem Befehl: `monit reload`

Solltet ihr einen Schreibfehler in der monit.cfg Datei haben, so wird euch die Kommandozeile drauf hinweisen.

Ihr könnte dann über `vi /usr/local/etc/monit.cfg` wieder die Datei öffnen und den Fehler beheben.

Jetzt müsst ihr noch in der Firewall den Port 2812 für den Zugriff auf die Monit Prozess-Überwachung freigeben.

Habt ihr eure Arbeiten abgeschlossen, so könnt ihr im Anschluss die Monit Prozess-Überwachungsseite in Eurem Webbrowser über folgenden Link aufrufen:

`http://ip-der-ccu:2812`

Im Anschluss sollte im Webbrowser die Monit Prozess-Überwachungsseite erscheinen.
