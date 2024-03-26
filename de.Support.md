Hallo,

Als Neuling mit dem Thema Homeassitant ist es mir leider nicht gelungen, die CCU3 einzubinden. 
Wie bin ich vorgegangen:

1. RaspberryMatic Software auf HA installiert, aber noch keinen Nutzer angelegt, da Benutzung erst später - mangels Stick - möglich. 
2. Via HACS Homatic Integration heruntergeladen und installiert. 
3. Unter Geräte geöffnet und versucht, die korrekten Daten für die CCU - nicht RaspberryMatic - einzugeben. Dabei habe ich lediglich die IP der CCU ohne Zusätze eingetragen. 
4. Nutzername und Passwort eingetragen (vorher auf Korrektheit überprüft).
5. Sysvar und Systembenachrichtigungen aktiviert
6. Absenden
7. Alle Häkchen auf der nächsten Seite gesetzt. Um die Ports habe ich mich erst einmal nicht geschert, sondern habe sie gelassen, wie sie sind.  

Leider bekomme ich die Nachricht, 
Ungültiges Konfiguration: Password is not valid

Das Passwort ist definitiv richtig. Was habe ich falsch gemacht?

Mit freundlichen Grüßen
Stefan


Nachtrag (4 Stunden später): mittlerweile hat die Integration geklappt. Der Fehler war, dass ich im Passwort ein Sonderzeichen hatte, welches zwar von der CCU akzeptiert wurde, nicht aber von HA. Konstruktive Kritik: es wäre schön, wenn dieser Punkt deutlicher - vielleicht fett und farblich markiert - dargestellt werden würde. 

Was mich außerdem interessiert, ob ich die Anfrage korrekt an den Support gestellt habe, oder ob ich etwas besser machen kann. 
Vielleicht kann ja jemand drauf antworten. 
