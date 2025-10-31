Dieses How‑to zeigt, wie sich auf **OpenCCU** ein **flexibles, aber bewusst einfach gehaltenes Alarmsystem** aufbauen lässt. OpenCCU bringt **keine** vorgefertigte „Alarm‑Logik“ mit – das ist Absicht, damit du dein System exakt auf deine Anforderungen zuschneiden kannst.

Die Anleitung dokumentiert ein **typisches Szenario** als **erweiterbares Grundgerüst**. Einzelne Aktionen (z. B. was bei einem Moduswechsel konkret geschaltet werden soll) hängen von deiner Installation ab und müssen angepasst werden. Das hier gezeigte Framework liefert dir einen **sauberen Startpunkt** samt **Best‑Practices**.

## Inhalt
* [Überblick](#überblick)
* [Alarm‑Modi](#alarm--modi)
  * [Systemvariable: `alarm_status`](#systemvariable-alarm_status)
  * [Programm: Modus setzen](#programm-modus-setzen)
  * [Programm: Modusaktionen](#programm-modusaktionen)
* [Alarm‑Trigger](#alarm--trigger)
  * [Systemvariable: `alarm_trigger`](#systemvariable-alarm_trigger)
  * [Programm: Trigger bei „shields‑up“](#programm-trigger-bei-shields-up)
  * [Programm: Trigger bei „max‑shields“](#programm-trigger-bei-max-shields)
* [Aktionen bei Trigger](#aktionen-bei-trigger)
* [Weitere Anregungen](#weitere-anregungen)
  * [Alarm‑Reset](#alarm--reset)
  * [Wiederholte Textnachrichten](#wiederholte-textnachrichten)
  * [Zeitgesteuertes Abschalten](#zeitgesteuertes-abschalten)

## Überblick

Das Beispiel nutzt drei **Modi** (Star‑Trek‑Anspielungen inklusive 😉):

1. **shields‑down** – Alarm **aus**  
2. **shields‑up** – **Außenhaut** gesichert (Türen/Fenster). Für Zeiten, in denen Personen im Gebäude sind (z. B. nachts).
3. **max‑shields** – **Vollschutz** (innen + außen). Für Abwesenheit; Innenbewegungen lösen ebenfalls aus.

Kernidee: Wir definieren **Systemvariablen** und erstellen **Programme**, die diese Variablen **setzen** und/oder auf deren **Änderung** reagieren.

---

## Alarm‑Modi

### Systemvariable: `alarm_status`

Als Erstes eine Systemvariable anlegen, die den aktuellen **Alarmmodus** speichert.

**WebUI:** `Einstellungen → Systemvariablen → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi%20_sysvar.png)

- **Name:** `alarm_status`  
- **Typ:** Werteliste  
- **Werte:** `shields-down; shields-up; max-shields`

> Tipp: Die Werte bleiben **absichtlich englisch**, damit sie in Screenshots/Beispielen 1:1 wiederzufinden sind.

### Programm: Modus setzen

Dieses Programm stellt den jeweils **aktiven Alarmmodus** ein (per Taster, Schalter o. Ä.).

**WebUI:** `Programme und Verknüpfungen → Programme → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi_auto-set1.png)  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi_auto-set2.png)  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi_auto-set3.png)

- **Name:** `ALARM - setMode`  
- **Beschreibung:** Trigger, die den Alarm‑Modus ändern

**Logik (in Worten):**
```
WENN ein Taster (Fernbedienung) kurz ODER lang gedrückt wird
UND der Modus NICHT bereits "shields-down" ist
DANN Modus SOFORT auf "shields-down" setzen

WENN ein Taster (Fernbedienung) kurz ODER lang gedrückt wird
ODER ein Lichtschalter lange gedrückt wird
UND der Modus NICHT bereits "shields-up" ist
DANN Modus mit 1 Minute Verzögerung auf "shields-up" setzen
   (Zeit, um noch etwas zu erledigen, z. B. Treppe hochgehen)

WENN ein Taster (Fernbedienung) kurz ODER lang gedrückt wird
UND der Modus NICHT bereits "max-shields" ist
DANN Modus mit 2 Minuten Verzögerung auf "max-shields" setzen
   (Zeit, um Haus zu verlassen und Tür zu schließen)
```

> Best‑Practice: Dieses Programm enthält **nur** Trigger/Conditions für den **Moduswechsel**. Was beim Wechsel **passiert**, kapseln wir in einem separaten Programm (siehe nächster Abschnitt).

### Programm: Modusaktionen

Hier werden die **Aktionen** hinterlegt, die beim **Wechsel** der Systemvariable `alarm_status` ausgeführt werden (Licht aus, Heizung anpassen, Benachrichtigung, …).

**WebUI:** `Programme und Verknüpfungen → Programme → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi_auto-action1.png)  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi_auto-action2.png)  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmmodi_auto-action3.png)

- **Name:** `ALARM - ModeActions`  
- **Beschreibung:** Aktionen bei Moduswechsel

**Logik (Beispiel):**
```
WENN "alarm_status" auf "shields-down" wechselt
DANN
  - Heizung auf Automatik
  - Außensirene deaktivieren (falls zuvor ausgelöst)
  - Statuslicht auf grün
  - Textnachricht versenden
  - …

SONST WENN "alarm_status" auf "shields-up" wechselt
DANN
  - Heizung auf Manuell (Solltemperatur X)
  - Statuslicht auf rot
  - (Bestimmte) Lichter ausschalten
  - Textnachricht versenden
  - …

SONST WENN "alarm_status" auf "max-shields" wechselt
DANN
  - Heizung auf Manuell (Solltemperatur X)
  - Statuslicht auf rot
  - Alle/spezifische Lichter ausschalten
  - Textnachricht versenden
  - …
```
> Idee: Bei „shields‑up“ nachts ggf. **keine** Heizung abschalten, bei „max‑shields“ (niemand zu Hause) **schon**.

---

## Alarm‑Trigger

Nun benötigen wir eine Möglichkeit, den **Alarm auszulösen**. Dafür nutzen wir erneut eine **Systemvariable**, über die sich **Verzögerungen** und **Folgeaktionen** sauber orchestrieren lassen.

### Systemvariable: `alarm_trigger`

**WebUI:** `Einstellungen → Systemvariablen → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmtrigger_sysvar.png)

- **Name:** `alarm_trigger`  
- **Typ:** Alarm  
- **Werte:** `true=aktiv`, `false=inaktiv`

> Jetzt legen wir Programme an, die abhängig vom **Modus** entscheiden, **ob** der Alarm ausgelöst werden soll.

### Programm: Trigger bei „shields‑up“

Für „shields‑up“ sollen **nur Außen‑Sensoren** (Türen/Fenster, Außenkameras etc.) zur Auslösung führen.

**WebUI:** `Programme und Verknüpfungen → Programme → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmtrigger_auto-shieldsup.png)

- **Name:** `ALARM - Alarm detection for shields-up`  
- **Beschreibung:** Bedingungen für eine Auslösung im Modus „shields‑up“

**Logik (Beispiel):**
```
WENN (Liste deiner Außen-Triggerbedingungen erfüllt ist)
UND "alarm_status" = "shields-up"
DANN Systemvariable "alarm_trigger" auf AKTIV setzen
```
> Optional: Eine **Verzögerung** einbauen, falls Türen/Fenster versehentlich geöffnet werden – so bleibt Zeit zum Schließen, bevor ein Alarm losgeht.

### Programm: Trigger bei „max‑shields“

Für „max‑shields“ kommt zusätzlich **Innen‑Erfassung** (Bewegung/Präsenz, Innen‑Türen) hinzu.

**WebUI:** `Programme und Verknüpfungen → Programme → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmtrigger_auto-maxshields.png)

- **Name:** `ALARM - Alarm detection for max-shields`  
- **Beschreibung:** Bedingungen für eine Auslösung im Modus „max‑shields“

**Logik (Beispiel):**
```
WENN (Liste deiner Triggerbedingungen – außen + innen – erfüllt ist)
UND "alarm_status" = "max-shields"
DANN Systemvariable "alarm_trigger" auf AKTIV setzen
```

---

## Aktionen bei Trigger

Jetzt definieren wir, **was** passieren soll, **wenn** der Alarm ausgelöst wurde – als eigenes Programm, das auf die Änderung von `alarm_trigger` reagiert.

**WebUI:** `Programme und Verknüpfungen → Programme → Neu`  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmtrigger_auto-triggeractions.png)

- **Name:** `ALARM - isTriggered`  
- **Beschreibung:** Aktionen bei ausgelöstem Alarm

**Logik (Beispiel):**
```
WENN "alarm_trigger" auf AKTIV wechselt
DANN
  - Außensirene(n) aktivieren
  - Lichter einschalten (ggf. mit leichter Verzögerung – guter Effekt, hilft auch bei Eigen‑Orientierung)
  - Textnachricht an Smartphone/Laptop senden
  - …
```
> **Rechtlicher Hinweis (DE):** In Deutschland darf eine **außen angebrachte** Sirene i. d. R. nur **180 Sekunden** laufen. Baue daher eine **Zeitabschaltung** ein.

---

## Weitere Anregungen

Ein paar ergänzende Ideen – gern erweitern/kontribuieren!

### Alarm‑Reset

Alarm quittieren, **ohne** den Modus zu ändern (z. B. Sirene aus, Modus bleibt „shields‑up“).  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmadditional_reset.png)

### Wiederholte Textnachrichten

Falls Benachrichtigungen leicht übersehen werden: **Wiederholung** alle 30 s.  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmadditional_repeatingmessage.png)  
Zeitplan:  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmadditional_repeatingmessage2.png)

### Zeitgesteuertes Abschalten

Im Modus „shields‑up“ morgens **automatisch** deaktivieren (vor dem Aufstehen).  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmadditional_offtime.png)  
Zeitplan:  
![](https://gitlab.kamaradski.com/kamaradski1/pub/-/raw/master/raspberrymatic/alarm/alarmadditional_offtime2.png)
