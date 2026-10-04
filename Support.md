## Bekannte Probleme

Im Folgenden sind bekannte Probleme (Bugs, Einschränkungen) samt möglicher Workarounds aufgeführt. **Bitte beachten:** Die vorgeschlagenen Maßnahmen richten sich teilweise an **erfahrene HomeMatic/Linux-Anwender**. Änderungen erfolgen auf eigenes Risiko; vorher immer ein [Backup](Administration#backup--restore) erstellen.

### 1) Geringe Sende-/Empfangsleistung des Funkmoduls

Die Reichweite der direkt auf einen Einplatinencomputer gesteckten Funkmodule (`RPI-RF-MOD`, `HM-MOD-RPI-PCB`) kann je nach Einbausituation geringer ausfallen als erwartet. Ob die Kommunikation durch Funkstörungen beeinträchtigt wird, lässt sich beim `RPI-RF-MOD` bzw. `HmIP-RFUSB` am [Carrier-Sense-Wert](FAQ#carrier-sense) auf der WebUI-Startseite erkennen. Mögliche Abhilfen:

* Das Funkmodul mithilfe einer Adapterplatine (`HB-RF-USB-2`, `HB-RF-ETH`) **abgesetzt** und möglichst zentral im Gebäude platzieren.
* Zusätzliche **Funk-Gateways** bzw. Access Points einsetzen (z. B. HM-LGW für HomeMatic, [HmIP-HAP](Tipps#homematicip-accesspoint-hmip-hap-als-hmip-gateway) für Homematic IP).
* Beim **Raspberry Pi 4** können an den **USB-3-Ports** angeschlossene Geräte (z. B. USB-SSDs) den Funkempfang eines GPIO-Funkmoduls erheblich stören. OpenCCU erkennt diese Konstellation und warnt mit der Alarmmeldung `WatchDog: rpi4-usb3`. In diesem Fall die USB-Geräte an einen USB-2-Port anschließen oder das Funkmodul mithilfe einer Adapterplatine abgesetzt betreiben.

### 2) Homematic IP-Geräte nach Neustart/Stromausfall nicht erreichbar

Startet OpenCCU ohne gültige Systemzeit – etwa nach einem Stromausfall, wenn keine Echtzeituhr (RTC) vorhanden ist und der Router bzw. die NTP-Zeitquelle noch nicht erreichbar ist – kann es passieren, dass einzelne oder alle Homematic IP-Geräte anschließend nicht mehr mit der Zentrale kommunizieren (Kommunikationsstörung), während HomeMatic-Geräte weiter funktionieren. Ursache ist die Behandlung des Homematic IP-Sicherheitszählers im Homematic IP-Dienst von eQ-3 (siehe [Issue #4274](https://github.com/OpenCCU/OpenCCU/issues/4274)).

**Vorbeugung:**
* Für eine gültige Systemzeit direkt beim Start sorgen: Das `RPI-RF-MOD` verfügt über eine eingebaute RTC; bei anderen Funkmodulen ein [RTC-Modul](Einleitung#verbesserte-hardwareintegration) verwenden bzw. sicherstellen, dass beim Start eine NTP-Zeitquelle erreichbar ist.
* Ab der nächsten OpenCCU-Version (nach 3.89.11.20260919) stellt OpenCCU beim Start zusätzlich die zuletzt bekannte Systemzeit wieder her, falls weder RTC noch NTP-Zeitquelle verfügbar sind.

**Bereits betroffene Geräte:** Diese lassen sich in der Regel durch kurzzeitiges Stromlosmachen (z. B. Batterie entnehmen) und – falls das nicht hilft – durch Zurücksetzen auf Werkseinstellungen und erneutes Anlernen wieder in Betrieb nehmen.

### 3) Kein Fortschritt bei Geräte-Firmware-Updates sichtbar

OpenCCU überträgt Geräte-Firmware von Homematic IP-Geräten **im Hintergrund**. Die damit verbundenen Abläufe liegen vollständig im Homematic IP-Dienst (`HMIPServer`) von eQ-3, der nur als Binärdatei bereitgestellt wird. OpenCCU kann daher **keine** genauere Fortschrittsanzeige bereitstellen.

---

Weitere gemeldete Probleme sowie mögliche Lösungen finden sich im **[Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues)** und in den [häufig gestellten Fragen (FAQ)](FAQ).

## Hilfe suchen

Bei Fragen oder Problemen rund um OpenCCU bitte wie folgt vorgehen:

1. Zuerst in dieser **Dokumentation** und in den **[häufig gestellten Fragen (FAQ)](FAQ)** nachsehen.
2. Im **[OpenCCU-Unterforum](https://homematic-forum.de/forum/viewforum.php?f=65)** des HomeMatic-Forums (deutschsprachig) bzw. in den **[GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions)** (englischsprachig) nach bereits vorhandenen Antworten suchen. Die allermeisten Themen wurden dort bereits diskutiert.
3. Falls keine Lösung zu finden ist, dort eine **neue Anfrage** stellen.

Der [Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues) auf GitHub dient ausschließlich der Entwicklung und ist **kein** Support-Kanal. Allgemeine Hilfeanfragen werden dort nicht beantwortet.

Damit schnell geholfen werden kann, sollte eine Anfrage folgende Angaben enthalten:

* die eingesetzte **OpenCCU-Version** (siehe **Einstellungen → Systemsteuerung → Zentralen-Wartung**),
* die **Plattform** (z. B. Raspberry Pi 5, Proxmox VE, Docker, Home Assistant App),
* das verwendete **Funkmodul** bzw. die Adapterplatine (z. B. `RPI-RF-MOD`, `HmIP-RFUSB`, `HB-RF-ETH`),
* eine möglichst genaue **Beschreibung** des Problems und der Schritte, die dazu geführt haben,
* relevante Auszüge aus den **Logdateien** (**Einstellungen → Systemsteuerung → Zentralen-Wartung → Logdatei herunterladen**, siehe auch [Log-Daten und Log-Level](WebUI-Benutzung#log-daten-und-log-level)).

## FAQ

Antworten auf häufig gestellte Fragen finden sich auf der Seite **[FAQ – Häufig gestellte Fragen](FAQ)**.

## Bugreports

Fehler in OpenCCU – einschließlich Fehlern in den von eQ-3 stammenden CCU-Komponenten (z. B. ReGaHss, HMIPServer, rfd) – werden im **[Issue-Tracker von OpenCCU](https://github.com/OpenCCU/OpenCCU/issues)** gemeldet. Dabei bitte Folgendes beachten:

1. Das Problem zuerst im [OpenCCU-Unterforum](https://homematic-forum.de/forum/viewforum.php?f=65) bzw. in den [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) diskutieren, bis klar ist, dass es sich tatsächlich um einen Fehler in OpenCCU handelt.
2. Prüfen, ob der Fehler nicht bereits im [Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues) gemeldet wurde, und ihn ggf. mit der **aktuellsten OpenCCU-Version** nachstellen.
3. Ein neues Issue mit der Vorlage **„Bug Report“** anlegen und alle Felder möglichst vollständig ausfüllen: Beschreibung des Fehlers und des erwarteten Verhaltens, Schritte zum Nachstellen, OpenCCU-Version, Plattform, Funkmodul sowie relevante Log-Auszüge.

Unvollständige oder nicht nachvollziehbare Fehlermeldungen können geschlossen werden – dies bitte nicht persönlich nehmen. Fehlt noch etwas, kann ein Issue jederzeit wieder geöffnet werden.

> [!IMPORTANT]
> **Sicherheitslücken** bitte gemäß der [Security Policy](https://github.com/OpenCCU/OpenCCU/blob/master/SECURITY.md) melden und dabei möglichst genau beschreiben, wie sich das Problem nachvollziehen lässt. Sicherheitskorrekturen erfolgen ausschließlich für die jeweils aktuelle Version.

## Featurerequests

Wünsche für neue Funktionen oder Verbesserungen sind willkommen:

1. Den Wunsch zuerst im [OpenCCU-Unterforum](https://homematic-forum.de/forum/viewforum.php?f=65) bzw. in den [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) vorstellen und diskutieren.
2. Anschließend ein neues Issue mit der Vorlage **„Feature Request“** im [Issue-Tracker](https://github.com/OpenCCU/OpenCCU/issues) anlegen und darin das zugrunde liegende Problem, die gewünschte Lösung sowie ggf. betrachtete Alternativen beschreiben.

## Mitarbeit & Weiterentwicklung

OpenCCU ist ein **freies, nicht-kommerzielles Community-Projekt** und lebt von **Feedback** und **Beiträgen** seiner Nutzer. Jeder kann auf verschiedene Weise mithelfen:

* **Hilfe im Forum:** Fragen anderer Nutzer im [OpenCCU-Unterforum](https://homematic-forum.de/forum/viewforum.php?f=65) bzw. in den [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) beantworten.
* **Dokumentation:** Dieses Wiki kann von **jedem** angemeldeten GitHub-Nutzer direkt bearbeitet werden (Schaltfläche **Edit** auf jeder Seite). Korrekturen, Ergänzungen und insbesondere **Übersetzungen** der deutschsprachigen Seiten ins Englische sind herzlich willkommen. Die deutschsprachigen Seiten bilden dabei die inhaltliche Grundlage.
* **Fehler melden und Funktionen vorschlagen:** siehe [Bugreports](#bugreports) und [Featurerequests](#featurerequests).
* **Entwicklung:** Code-Beiträge sind per **Pull Request** im [OpenCCU-Repository](https://github.com/OpenCCU/OpenCCU) willkommen. Dabei gilt:
  1. Zuerst ein Issue anlegen (sofern noch nicht vorhanden), das das Problem und den geplanten Lösungsansatz beschreibt.
  2. Das Repository in das eigene GitHub-Konto forken und die Änderungen dort umsetzen.
  3. Die Änderungen möglichst in **einem** Commit mit aussagekräftiger Beschreibung zusammenfassen und den Pull Request mit Verweis auf das Issue einreichen.
  4. Mit dem Einreichen wird akzeptiert, dass der Beitrag unter der **Apache-2.0-Lizenz** veröffentlicht wird (siehe [CONTRIBUTING.md](https://github.com/OpenCCU/OpenCCU/blob/master/CONTRIBUTING.md)).

  Wie OpenCCU selbst gebaut werden kann, beschreibt [DEVELOPMENT.md](https://github.com/OpenCCU/OpenCCU/blob/master/DEVELOPMENT.md). Für alle Interaktionen mit dem Projekt gilt der [Code of Conduct](https://github.com/OpenCCU/OpenCCU/blob/master/CODE_OF_CONDUCT.md).

### Projekt unterstützen

Wer die Weiterentwicklung von OpenCCU auch finanziell unterstützen möchte, kann dies per [PayPal-Spende](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=RAQSDY9YNZVCL) oder über [GitHub Sponsors](https://github.com/sponsors/OpenCCU) tun.

Vielen Dank für jede Unterstützung – jede Rückmeldung hilft, OpenCCU weiter zu verbessern.
