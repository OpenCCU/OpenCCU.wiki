## Allgemein

Bei Problemen und/oder Fragen zu OpenCCU oder HomeMatic lohnt sich eine Suche im
[HomeMatic-Forum](https://homematic-forum.de/). Die allermeisten Themen wurden dort bereits
diskutiert und entsprechende Lösungen beschrieben.

## Duty Cycle

### Was ist ein Duty Cycle?

HomeMatic funkt im lizenzfreien 868-MHz-Band. Grundsätzlich kann jeder Geräte in diesem Band
betreiben. Die gesetzlichen Bestimmungen für dieses Band besagen, dass jedes Gerät nur **1 % pro
Stunde** senden darf, damit andere Teilnehmer ebenfalls kommunizieren können. Das bedeutet:
Jedes HomeMatic-Gerät hat maximal **36 Sekunden Sendezeit pro Stunde**. Sind diese verbraucht,
darf das Gerät für eine Stunde **nicht** weiter senden.

Der Duty Cycle der HomeMatic-Zentrale ist meist der entscheidende, da diese in der Regel die
meiste Kommunikation übernimmt. Daher wird der Duty Cycle in der WebUI-Startseite für jedes
angeschlossene Funkmodul angezeigt (internes Funkmodul sowie LAN-Gateways). Steht dieser Wert
auf **100 %**, darf das Funkmodul vorerst **nicht** weiter senden – Aktoren lassen sich dann
z. B. nicht mehr ansprechen und Quittungspakete an Aktoren/Sensoren können nicht übertragen werden.

Viele Aktoren und einige Sensoren signalisieren einen eigenen, erreichten Duty Cycle über eine
**rote LED**.

### Was tun bei hohem Duty Cycle?

Häufig ist ein zu hoher Duty Cycle auf **ungünstige Programmierung** zurückzuführen – etwa wenn
Programme wiederholt Schaltbefehle an Aktoren senden, obwohl sich diese bereits im gewünschten
Zustand befinden. Eine Suche im [HomeMatic-Forum](https://homematic-forum.de/) lohnt sich; das
Thema ist dort ausführlich behandelt und es finden sich zahlreiche praxisnahe Hinweise.

Ein weiterer Grund können **ungünstig konfigurierte Aktoren** sein. Vor allem **Energiemess-Aktoren**
können bei falschen Einstellungen sehr häufig große Datenmengen an die Zentrale senden und so den
Duty Cycle stark erhöhen.

## Abstürze / Instabilitäten

### Meine OpenCCU stürzt regelmäßig nachts ab oder startet automatisch neu. Woran kann das liegen?

Ursache können der nächtliche **„Bad-Blocks“-Check** oder das wöchentlich durchgeführte
**`fstrim`** sein. Eigentlich dienen diese Prüfungen dazu, rechtzeitig vor Fehlern des
Datenträgers per Alarmmeldung zu warnen. Unter bestimmten Umständen kann jedoch bereits das
Ausführen der Prüfung zum Absturz oder Neustart der OpenCCU führen.

In diesem Fall ist davon auszugehen, dass der Datenträger (z. B. **SD-Karte**) bereits
**defekt** ist. Daher umgehend ein **[Backup erstellen](Administration#backup--restore)**, anschließend OpenCCU
auf einer **neuen SD-Karte** [frisch installieren](Installation#grundinstallation-hardware)
und das zuvor erstellte Backup **[wiederherstellen](Administration#restore--wiederherstellung)**. Empfohlen wird die
Verwendung hochwertiger **„High-Endurance“-SD-Karten**.
