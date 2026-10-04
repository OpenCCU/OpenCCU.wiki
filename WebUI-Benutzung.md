## Log-Daten und Log-Level

Meldungen und Ereignisse auf Geräteebene (z. B. zyklische Statusmeldungen von Aktoren/Sensoren) findest du hier:

- **Startseite → Status und Bedienung → Systemprotokoll**  
  Dort kannst du Einträge **aktualisieren**, **löschen** und die Daten über den Browser **herunterladen**. In gewissem Rahmen lassen sich die erzeugten Statusmeldungen über die **Gerätekonfiguration** einschränken.

Weiterführende Log-Funktionen – inkl. Log-Level und **Syslog** – findest du unter:

- **Startseite → Einstellungen → Systemsteuerung → Zentralen-Wartung → Fehlerprotokoll**  
  Auch hier können die aktuellen Log-Daten über den Browser **exportiert** werden.

Eine dritte Quelle für Log-Daten und ggf. eigene Log-Einstellungen ergibt sich abhängig von installierter Zusatzsoftware:

- **Startseite → Einstellungen → Systemsteuerung → Zusatzsoftware**  
  Detailinformationen und Konfigurationsmöglichkeiten entnimmst du bitte der **Dokumentation des jeweiligen Add-ons**.

---

## Installation eines Zertifikats einer privaten PKI

Wenn du eine **eigene PKI** betreibst und das **Root-Zertifikat** bereits auf deine Endgeräte verteilt hast, kannst du im Webserver von OpenCCU ein **von deiner CA signiertes Zertifikat** verwenden. Voraussetzung ist das **vom Webserver erwartete Datei-/Formatlayout**:

- Die Datei muss **`server.pem`** heißen.
- Die Inhalte werden in **einer** PEM-Datei in **dieser Reihenfolge** abgelegt:
  1. **Private Key** des Server-Zertifikats
  2. **Zertifikatskette** bestehend aus
     - Root-Zertifikat der **CA**
     - Zertifikate der **Intermediate-CAs**
  3. **Server-Zertifikat**

Ein Beispielaufbau (PEM-Blöcke jeweils vollständig einfügen):

```
-----BEGIN PRIVATE KEY-----
…Inhalt des privaten Schlüssels…
-----END PRIVATE KEY-----
-----BEGIN CERTIFICATE-----
…Zertifikat der Root-CA…
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
…Zertifikat der Intermediate-CA…
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
…Server-Zertifikat…
-----END CERTIFICATE-----
```

> Hinweis: Es werden nur die **eigentlichen Zertifikatsinhalte** verarbeitet. Achte auf vollständige und korrekt angeordnete PEM-Blöcke.

### Upload

- **Per WebUI:** Upload über die entsprechende Seite in der Zentralen-Wartung.
- **Per SCP:** Alternativ kann die Datei per `scp` auf das System kopiert werden:
  ```bash
  scp server.pem root@<openccu-DNS-Name-oder-IP>:/usr/local/etc/config
  ```

> **Wichtig:** Nach einem Upload per SCP wird der **Webserver nicht automatisch neu gestartet**. Das neue Zertifikat ist erst **nach einem Neustart des Webservers** aktiv.
