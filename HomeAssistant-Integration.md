<img src="images/ha/ha-integration-step0.png" width="400px" align="right">

Nachdem OpenCCU entweder als **[Home Assistant App](Installation-HomeAssistant)** oder als **[eigenständiges CCU-Betriebssystem](Installation)** installiert wurde, lässt sich **Home Assistant (HA)** direkt mit der **Homematic / Homematic IP**-Zentrale verbinden. Damit können alle Homematic / Homematic IP-Geräte aus Home Assistant heraus gesteuert und in die umfangreichen Automatisierungsfunktionen von Home Assistant eingebunden werden.

Die Anbindung erfolgt über die Integration **[Homematic(IP) Local for OpenCCU](https://github.com/SukramJ/homematicip_local)**, die über den **Home Assistant Community Store (HACS)** installiert wird. Die folgende Anleitung beschreibt die Einrichtung, sobald OpenCCU läuft. Ausführliche Informationen zur Integration finden sich in deren **[Dokumentation](https://sukramj.github.io/aiohomematic/user/homeassistant_integration/)**.

## Voraussetzungen

* Eine **aktuelle Home-Assistant-Version** (die jeweils aktuelle Version der Integration setzt eine aktuelle Home-Assistant-Version voraus, siehe deren Dokumentation).
* Ein **Benutzer mit Administratorrechten** in der OpenCCU-WebUI. Das Passwort dieses Benutzers darf **ausschließlich** folgende Zeichen enthalten: `A-Z`, `a-z`, `0-9` sowie `. ! $ ( ) : ; # -`. Andere Sonderzeichen werden von OpenCCU zwar akzeptiert, führen bei der Integration aber zu Anmeldefehlern („Password is not valid“).
* Die **Firewall** von OpenCCU muss Zugriffe des Home-Assistant-Systems auf die benötigten Schnittstellen erlauben (siehe Schritt 4 unten).

---

## Einrichtung des Home Assistant Community Store (HACS)

Damit Home Assistant mit OpenCCU verbunden werden kann, wird zunächst der **Home Assistant Community Store (HACS)** benötigt, über den die Integration installiert wird. Ist HACS bereits installiert, kann direkt mit der [Einrichtung der Integration](#einrichtung-der-integration-homematicip-local-for-openccu) fortgefahren werden.

> [!TIP]
> Statt der im Folgenden beschriebenen Installation über ein Terminal kann HACS unter Home Assistant OS auch über die App **„Get HACS“** installiert werden: Dazu das App-Repository `https://github.com/hacs/addons` hinzufügen, unter **Einstellungen → Apps** die App **Get HACS** installieren und starten und den Anweisungen im Protokoll der App folgen. Anschließend mit Schritt 6 fortfahren. Details siehe **[HACS-Dokumentation](https://hacs.xyz/docs/use/download/download/)**.

1. **Erweiterten Modus aktivieren**
   In der Home-Assistant-Oberfläche unten links auf das **Benutzerprofil** klicken und den **Erweiterten Modus** aktivieren.
   ![](images/ha/ha-integration-step1.png)

2. **App „Terminal & SSH“ installieren**
   Unter **Einstellungen → Apps** den App Store öffnen, nach **SSH** suchen, eine Terminal-App (z. B. **Advanced SSH & Web Terminal**) auswählen und installieren.
   ![](images/ha/ha-integration-step2.png)

3. **SSH-Zugang konfigurieren**
   Im Reiter **Konfiguration** der App entweder einen autorisierten SSH-Schlüssel oder ein Passwort hinterlegen, um sich mit der Kommandozeile verbinden zu können.
   ![](images/ha/ha-integration-step4.png)

4. **Terminal öffnen**
   Die App starten und deren **Web-Oberfläche** öffnen, um eine Terminal-Sitzung innerhalb von Home Assistant zu erhalten.
   ![](images/ha/ha-integration-step6.png)

5. **HACS installieren**
   Im Terminal folgenden Befehl ausführen, um HACS zu installieren:
   ```sh
   wget -O - https://get.hacs.xyz | bash -
   ```
   ![](images/ha/ha-integration-step7.png)

6. **Home Assistant neu starten**
   Home Assistant neu starten (**Einstellungen → System → Neu starten**), um die HACS-Installation abzuschließen.
   ![](images/ha/ha-integration-step8.png)

7. **HACS-Integration hinzufügen**
   Unter **Einstellungen → Geräte & Dienste** auf **+ Integration hinzufügen** klicken, nach **HACS** suchen und die Integration hinzufügen. Die angezeigten Hinweise bestätigen.
   ![](images/ha/ha-integration-step9.png)

8. **HACS mit GitHub autorisieren**
   HACS nutzt GitHub als Quelle für seine Repositories. Zum Abschluss der Einrichtung mit dem eigenen **github.com**-Konto anmelden und den angezeigten Gerätecode bestätigen.
   ![](images/ha/ha-integration-step11.png)

9. **HACS öffnen**
   Nach der Installation erscheint in der Seitenleiste von Home Assistant ein eigener Eintrag **HACS**.
   ![](images/ha/ha-integration-step13.png)

10. **Einrichtung abschließen**
    Unter **Entwicklerwerkzeuge → YAML** die **Konfiguration prüfen** und Home Assistant anschließend **erneut neu starten**.
    ![](images/ha/ha-integration-step14.png)

> **Hinweis:** Nach einer frischen HACS-Installation Home Assistant für **10–15 Minuten** laufen lassen, damit HACS die Repository-Daten von GitHub abrufen kann. Je nach Verbindung kann dies auch länger dauern.

---

## Einrichtung der Integration „Homematic(IP) Local for OpenCCU“

Mit installiertem HACS kann nun die Integration **Homematic(IP) Local for OpenCCU** installiert und Home Assistant mit OpenCCU (App oder eigenständiges System) verbunden werden:

1. **Integration in HACS suchen**
   In **HACS** nach **homematic** suchen und **Homematic(IP) Local for OpenCCU** auswählen.
   ![](images/ha/ha-integration-step17.png)

2. **Aktuelle Version herunterladen**
   Im folgenden Dialog die **aktuellste** Version auswählen (die im Screenshot gezeigte Version ignorieren) und über **Herunterladen** installieren. Anschließend Home Assistant neu starten.
   ![](images/ha/ha-integration-step18.png)

3. **Hostnamen der OpenCCU App ermitteln** (nur bei Nutzung der Home Assistant App)
   Unter **Einstellungen → Apps** die App **OpenCCU** auswählen und den dort angezeigten **Hostnamen** (z. B. `xxxxxx-openccu`) notieren. Sicherstellen, dass die App läuft.
   ![](images/ha/ha-integration-step20.png)

4. **Firewall von OpenCCU freigeben**
   In der OpenCCU-WebUI unter **Einstellungen → Systemsteuerung → Firewall konfigurieren** sicherstellen, dass die **Homematic XML-RPC API** und die **Remote Homematic-Script API** vom Home-Assistant-System aus erreichbar sind. Die Integration nutzt u. a. die XML-RPC-Ports **2000–2010** sowie **80/443** (JSON-RPC). Die vollständige Liste der benötigten Ports findet sich in der [Dokumentation der Integration](https://github.com/SukramJ/homematicip_local?tab=readme-ov-file#firewall-and-required-ports).

5. **Integration in Home Assistant hinzufügen**
   Unter **Einstellungen → Geräte & Dienste** auf **+ Integration hinzufügen** klicken, nach **homematic** suchen und **Homematic(IP) Local for OpenCCU** auswählen.
   ![](images/ha/ha-integration-step19.png)

6. **Integration konfigurieren**
   Im Konfigurationsdialog angeben:
   - **Benutzername** und **Passwort** eines Benutzers mit Administratorrechten aus der OpenCCU-WebUI. Groß-/Kleinschreibung beachten; das Passwort darf nur die oben unter [Voraussetzungen](#voraussetzungen) genannten Zeichen enthalten.
   - **Hostname bzw. IP-Adresse** der OpenCCU. Bei der Home Assistant App den zuvor notierten **internen Hostnamen** verwenden.

   Die Konfiguration sollte etwa so aussehen:
   ![](images/ha/ha-integration-step21.png)

7. **Schnittstellen auswählen**
   Die von OpenCCU bereitgestellten Schnittstellen auswählen (BidCos-RF, Homematic IP, virtuelle Geräte usw.). Schnittstellen für **nicht vorhandene** Hardware **nicht** auswählen, da Home Assistant sonst beim Start Fehler melden kann.
   ![](images/ha/ha-integration-step22.png)

8. **Einrichtung abschließen**
   Home Assistant listet nun alle erkannten **Homematic / Homematic IP**-Geräte von OpenCCU auf. Jedem Gerät kann direkt oder später ein **Bereich** zugewiesen werden; mit **Fertig** wird die Einrichtung abgeschlossen.
   ![](images/ha/ha-integration-step23.png)

9. **Funktion prüfen**
   Der neue Eintrag **Homematic(IP) Local for OpenCCU** erscheint unter **Einstellungen → Geräte & Dienste** und zeigt die Anzahl der gefundenen Geräte, Dienste und Entitäten an.
   ![](images/ha/ha-integration-step24.png)

10. **Geräteparameter ansehen**
    Über die Geräteanzahl gelangt man zur Geräteliste. Dort lassen sich auch Diagnoseparameter wie **Duty-Cycle-Level** und **Carrier-Sense-Level** (siehe [FAQ](FAQ#carrier-sense)) einsehen (Beispiel mit `HmIP-RFUSB`):
    ![](images/ha/ha-integration-step25.png)

Damit stehen die **Homematic / Homematic IP**-Geräte in Home Assistant für Automatisierungen, Dashboards usw. zur Verfügung.

> [!NOTE]
> Wurde zuvor die Integration für ein **RaspberryMatic**-Add-on genutzt, ist beim Wechsel zur OpenCCU App lediglich der Hostname in der Integration anzupassen (siehe [Migration des RaspberryMatic HA-Add-ons](Installation#migration-des-raspberrymatic-ha-add-ons)).

---

## Weitere Informationen

- **[Dokumentation der Integration](https://sukramj.github.io/aiohomematic/user/homeassistant_integration/)** (englisch)
- **YouTube (🇩🇪)** – „RaspberryMatic AddOn auf Home Assistant installieren und einrichten 2022“ vom Kanal **simon42** (noch unter dem früheren Namen RaspberryMatic)
  [![RaspberryMatic AddOn auf Home Assistant](https://img.youtube.com/vi/6HNJyGrAEmQ/mqdefault.jpg)](https://www.youtube.com/watch?v=6HNJyGrAEmQ)
