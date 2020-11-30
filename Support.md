## Bekannte Probleme
Im Folgenden findet sich eine Liste mit bekannten Problemen bzw. Bugs und ggf. auch mit möglichen Szenarien wie man diese Fehler umgehen kann bzw. ob diese bereits bekannt/behoben wurden. Bitte hierbei beachten, dass die Lösungsansätze hier experimentell sind und nur von geübten HomeMatic/Linux Nutzern vorgenommen werden sollten.

* **Schlechte Empfangs/Sendequalität des Funkmodul:**

  Die Antenne des von eQ3/ELV vertriebenen Funkmoduls für den RaspberryPi (HM-MOD-RPI-PCB, RPI-RF-MOD) hat tendenziell eine schlechtere Empfangs/Sendequalität als eine CCU2 selbst. Um somit alle HomeMatic Geräte in einem Haus korrekt zu erreichen kann es mitunter notwendig sein einen oder mehrere Funkgateways bzw. eine alternative Antennenvariante (siehe http://homematic-forum.de/forum/viewtopic.php?f=27&t=27287) einzusetzen.

* **Keine RealTimeClock (RTC) im RaspberryPi:**

  Da ein RaspberryPi standardmäßig über keine sogenannte RealTimeClock (RTC) verfügt, kommt es beim Hochfahren dazu, dass die Uhrzeit bis zur erfolgreichen Synchronisation mit einem Zeitserver (NTP Server) auf den 1.1.1970 gestellt ist und somit mitunter CCU Funktionen nur eingeschränkt funktionieren können. Wie man ein solches RTC-Modul in einem RaspberryPi innerhalb von RaspberryMatic in Betrieb nehmen kann ist hier beschrieben: http://homematic-forum.de/forum/viewtopic.php?f=56&t=27684

* **homematicIP Geräte bzw. das homematicIP Anlernen funktioniert nicht nach einem CCU2 Konfigurations-Restore:**

  Je nachdem zu welchem Zeitpunkt bzw. mit welcher CCU2-Firmware an einer CCU2 ein homematicIP Gerät angelernt wurde kann es bei einem Umstieg von einer CCU2 zu RaspberryMatic dazu kommen das homematicIP-Geräte unter RaspberryMatic nicht funktionieren und/oder der homematicIP-Anlernmodus nicht mehr gestartet werden kann. Der Grund hierfür ist, dass die bzw. ein homematicIP Gerät(e) mit einer Betafirmware der CCU2 mit homematicIP Support angelernt wurden und hier ein fester Netzwerkschlüssel verwendet wurde der so unter RaspberryMatic nicht mehr funktioniert. In diesem Fall muss man leider wie folgt vorgehen und alle homematicIP Geräte erneut frisch (inkl. Werksreset) neu anlernen:

  1. Via SSH (als Nutzer `root`) folgendes Kommando unter RaspberryMatic ausführen:

     ```rm -rf /etc/config/hmip_*.conf /etc/config/crRFD/*```
  2. RaspberryMatic neustarten
  3. Probieren ob nach dem neuen Hochfahren der homematicIP-Anlernmodus wieder funktioniert
  4. Alle homematicIP Geräte werksresetten und komplett neu anlernen

* **Status für die Firmware Updates nicht einsehbar:**

  Das RaspberryMatic-System überträgt die Firmware-Daten im Hintergrund an die Geräte. Da diese Funktionalität komplett im Closed Source HMIPServer.jar von eQ3 ist, kann RaspberryMatic keine Fortschrittsanzeige oder ähnliches implementieren. Sollte EQ3 den HMIPServer.jar in Zukunft ebenfalls im Quellcode freigeben, kann an diesem Fall gearbeitet werden.

Weitere gemeldete/verifizierte Probleme bzw. Lösungsansätze können natürlich auch im [Issue-Tracker](https://github.com/jens-maus/RaspberryMatic/issues) gefunden werden. Bitte diesen auch nutzen um neue, verifizierte und reproduzierbare Probleme zu melden.

## Mitarbeit / Weiterentwicklung
Da es sich bei RaspberryMatic um ein freies, nicht-kommerzielles Community-Projekt handelt ist es natürlich stark auf die Hilfestellung und das Feedback aus der Community angewiesen. Damit auch in Zukunft eine Weiterentwicklung auf hohem Niveau gewährleistet werden kann soll hier explizit zur Beteiligung an der Weiterentwicklung von RaspberryMatic aufgerufen werden, denn es gibt diesbzgl. noch einige Ideen die umgesetzt werden könnten. Neben direkten Weiterentwicklungen kann man sich natürlich auch (falls das KnowHow fehlt) auch auf anderen Wegen an der Entwicklung von RaspberryMatic beteiligen:

* **Direkte Entwicklungsbeteiligung:** Bitte mittels Pull-Requests oder direkten Patches im [RaspberryMatic Projekt auf GitHub](https://github.com/jens-maus/RaspberryMatic) beteiligen.
* **Melden von Fehlern / Bug reports:** Bitte den [GitHub-Issue-Tracker](https://github.com/jens-maus/RaspberryMatic/issues) des RaspberryMatic Projektes nutzen
* **Melden von Erweiterung/Featurewünschen:** Bitte den [GitHub-Issue-Tracker](https://github.com/jens-maus/RaspberryMatic/issues) des RaspberryMatic Projektes nutzen