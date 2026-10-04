Nachfolgend findest du praxisnahe Hinweise rund um OpenCCU – von Gateway-Besonderheiten über Programm-Kniffe bis zu Systemoptionen.


---

## homematicIP AccessPoint (HmIP-HAP) als HmIP-Gateway

Ab **Firmware 3.53.30.x** kann der **HmIP-HAP** als **Gateway zur Reichweitenerweiterung** von **Homematic IP**-Geräten genutzt werden (ausschließlich HmIP; für klassisches HomeMatic sind weiterhin BidCos-RF-LAN-Gateways nötig).

> **Wichtig:** Für den Betrieb eines HmIP-HAP an OpenCCU ist ein **`RPI-RF-MOD`** **oder** **`HmIP-RFUSB`** erforderlich. Ein **`HM-MOD-RPI-PCB`** oder andere ältere Funkmodule sind **nicht kompatibel**.

Ab **Firmware 3.69.7.x** ist das unten beschriebene Sonderverfahren **nicht mehr erforderlich**: Der **HmIP-HAP** kann wie **jedes andere HmIP-Gerät** direkt angelernt werden. Danach lassen sich weitere HmIP-Geräte hinzufügen.

### Vorgehen bis Firmware 3.69.7.x

1. **HAP zweimal zurücksetzen**
   1. HAP **stromlos** machen.
   2. Strom **wieder verbinden** und **gleichzeitig** den Knopf **4 s** drücken → LED **gelb blinkend**.
   3. Knopf **kurz loslassen**, erneut **4 s** drücken → LED **kurz grün**.
   4. Mindestens **10 s** warten, bis die LED **dauerhaft blau** leuchtet, dann die Schritte **i.–iii.** **wiederholen**.
2. In der OpenCCU erscheint der HAP unter **„Access Points mit inkompatibler FW“** → **Firmware-Update** ausführen.
3. Nach Abschluss kann der HAP **wie ein normales HmIP-Gerät angelernt** werden. Ggf. erscheint er erst nach einem **Zentralen-Neustart** im Posteingang.

#### Troubleshooting (Anlernen / FW-Update)

- Bei aktiver **OpenCCU-Firewall** den **Port 9293** freigeben.
- Direkt nach Start von **Schritt 2** testweise dem HAP im Router **den Internetzugang sperren**, damit kein Cloud-Update dazwischenfunkt (verhindert u. U. rot blinkende LED).
- Dem HAP **feste IP** zuweisen (Router-DHCP-Reservierung oder **eQ-3 NetFinder**).
- **IGMP Snooping** in Switches kann Multicast-Traffic stören; bei Problemen Snooping **deaktivieren**. **DLAN/Powerline** möglichst **nicht verwenden**.
- Taucht der HAP nicht im Posteingang auf: OpenCCU **1–2× neu starten**.


---

## Negierte Bedingungen in Programmen

Ab **OpenCCU 3.53.x** lassen sich Bedingungen in Programmen **negieren**. Ein Programm löst dann **nur aus**, wenn die angegebene Bedingung **nicht** wahr ist.

Zwischen **Systemvariable/Gerät** und **Zustand** gibt es dafür ein zusätzliches Dropdown-Feld:

![rm_negation1](https://user-images.githubusercontent.com/2418128/94142031-ea0f8f00-fe6d-11ea-8b46-101abc98b3b5.png)

Standard ist **leer**; wähle **„nicht“**, um die Bedingung zu negieren:

![rm_negation2](https://user-images.githubusercontent.com/2418128/94142032-eb40bc00-fe6d-11ea-9cd5-5adf26a37ae5.png)

**Beispiel – Fenster nicht geschlossen (Drehgriffkontakt):**

_Herkömmlich:_
```text
Wenn:
  Gerät "Mein Drehgriffkontakt" bei "Gekippt"  "Bei Änderung auslösen"
ODER
  Gerät "Mein Drehgriffkontakt" bei "Offen"    "Bei Änderung auslösen"
Dann:
  ...
```

_Mit Negation:_
```text
Wenn:
  Gerät "Mein Drehgriffkontakt" "Nicht" bei "Geschlossen"  "Bei Änderung auslösen"
Dann:
  ...
```

So lässt sich auch bei **Wertelisten-Systemvariablen** elegant „alles außer …“ abbilden – ebenso bei **String-Systemvariablen**.

Siehe auch: [HomeMatic-Forum](https://homematic-forum.de/forum/viewtopic.php?f=65&t=58295).


---

## Zeitmodul mit erweiterter Astro-Funktion (Offset und Limit)

Seit **OpenCCU 3.51.x** unterstützt die Astro-Funktion **Offsets** und **Limits**. Damit kann ein Programm z. B. **30 Minuten vor Sonnenaufgang** auslösen und die Bedingung **30 Minuten nach Sonnenaufgang** wieder **unwahr** werden lassen.

**Beispiel:**

![tipps_astro_offset](https://user-images.githubusercontent.com/2418128/94141286-cc8df580-fe6c-11ea-88dc-526144cab0a9.png)

Lässt du den Wert hinter **„oder für“** leer, bleibt die Bedingung wie bisher bis zum **nächsten** Wechsel von **Sonnenauf-/-untergang** gültig.


---

## Überwachung der Internet-Verbindung deaktivieren

> **Seit 3.59.6.20211009** lässt sich die Überwachung bequem in der WebUI umschalten:  
> **Startseite → Einstellungen → Systemsteuerung → Erweiterte Einstellungen**.

Standardmäßig meldet der OpenCCU-Watchdog **„No internet connection detected“**, wenn die Internetverbindung längere Zeit ausfällt. Wer diese Überwachung **deaktivieren** möchte, kann das alternativ per **Kommandozeile** oder **ReGa-Skript** tun.

> **Hinweis:** Für das **Anlernen von Homematic IP**-Geräten ist eine **funktionierende Internetverbindung** erforderlich (Schlüsselaustausch mit eQ-3-Servern). Auch beim **Wechsel des Funkmoduls** werden Schlüssel online **erneuert**.

### Variante 1 – per SSH

```sh
# Überwachung deaktivieren
touch /etc/config/internetCheckDisabled

# Überwachung wieder aktivieren
rm -f /etc/config/internetCheckDisabled
monit monitor internetCheck
```

### Variante 2 – per ReGa-Skript (WebUI → Skript testen)

```c++
! Deaktivieren
system.Exec("touch /etc/config/internetCheckDisabled");
```

```c++
! Aktivieren
system.Exec("rm -f /etc/config/internetCheckDisabled; monit monitor internetCheck");
```
