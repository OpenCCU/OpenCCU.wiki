## Bekannte Probleme

Im Folgenden sind bekannte Probleme (Bugs, Einschränkungen) samt möglicher Workarounds aufgeführt. **Bitte beachten:** Die vorgeschlagenen Maßnahmen sind teils **experimentell** und richten sich an **erfahrene HomeMatic/Linux-Anwender**. Änderungen erfolgen auf eigenes Risiko.

### 1) Geringe Sende-/Empfangsleistung des Funkmoduls

Die Antenne der von eQ-3/ELV vertriebenen Funkmodule für den Raspberry Pi (**HM-MOD-RPI-PCB**, **RPI-RF-MOD**) erreicht in der Praxis mitunter eine geringere Reichweite als die CCU2. Um alle Geräte zuverlässig zu erreichen, können **Funk-Gateways** oder eine **alternative Antenne** sinnvoll sein (siehe Diskussion im Forum: <http://homematic-forum.de/forum/viewtopic.php?f=27&t=27287>).

### 2) Keine RTC (Real-Time-Clock) am Raspberry Pi

Da ein Raspberry Pi ab Werk **keine RTC** besitzt, steht die Systemzeit nach dem Booten bis zur NTP-Synchronisation häufig auf **1.1.1970**. Das kann CCU-Funktionen beeinträchtigen. Wie eine RTC unter OpenCCU in Betrieb genommen werden kann, ist hier beschrieben: <http://homematic-forum.de/forum/viewtopic.php?f=56&t=27684>.

### 3) Homematic IP funktioniert nach CCU2-Restore nicht (Anlernmodus gesperrt)

Je nach Zeitpunkt/Firmwarestand, mit dem an einer **CCU2** Homematic IP-Geräte angelernt wurden, kann es nach einem Umstieg zu OpenCCU passieren, dass **Homematic IP** nicht funktioniert bzw. der **Anlernmodus** nicht startet. Ursache ist häufig ein **fest hinterlegter Netzwerkschlüssel** aus einer früheren CCU2-Beta-Firmware, der unter OpenCCU **nicht** gültig ist.

**Vorgehen (alles unter OpenCCU ausführen):**

1. Per **SSH** als `root` anmelden und Konfigurationsreste entfernen:
   ```bash
   rm -rf /etc/config/hmip_*.conf /etc/config/crRFD/*
   ```
2. **Neustart** von OpenCCU.
3. Prüfen, ob der **Homematic IP-Anlernmodus** wieder startet.
4. **Alle Homematic IP-Geräte auf Werkseinstellungen** zurücksetzen und **neu anlernen**.

> **Achtung:** Der obige `rm -rf`-Befehl löscht Konfigurationsdateien unwiderruflich. Vorher **Backup** erstellen!

### 4) Kein Fortschritt bei Geräte-Firmware-Updates sichtbar

OpenCCU überträgt Geräte-Firmware **im Hintergrund**. Die damit verbundenen Abläufe liegen vollständig in der proprietären **`HMIPServer.jar`** von eQ-3. OpenCCU kann daher **keine** Fortschrittsanzeige implementieren. Sollte eQ-3 den HMIPServer künftig **als Open Source** bereitstellen, kann diese Funktionalität überprüft und ggf. ergänzt werden.

---

Weitere gemeldete/verifizierte Probleme sowie mögliche Lösungen finden sich im **[Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues)**. Bitte diesen auch verwenden, um **neue, reproduzierbare** Fehler zu melden (inkl. Versionsangaben, Hardware/Hypervisor, Reproduktionsschritte, Logs).

## Mitarbeit & Weiterentwicklung

OpenCCU ist ein **freies, nicht-kommerzielles Community-Projekt** und lebt von **Feedback** und **Beiträge**n der Nutzenden. So kannst du helfen:

- **Direkte Entwicklung:** Per **Pull Request** oder Patch im **[OpenCCU-Repository](https://github.com/OpenCCU/OpenCCU)** mitarbeiten.
- **Fehler melden:** Reproduzierbare Bugs im **[Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues)** dokumentieren.
- **Feature-Wünsche einreichen:** Ebenfalls über den **[Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues)** (mit Anwendungsfall, Nutzen, ggf. Mockups).

Vielen Dank für deine Unterstützung – jede Rückmeldung hilft, OpenCCU weiter zu verbessern.
