Ein Backup enthält alle Nutzungsdaten der RaspberryMatic (Programme, Einstellungen, usw.) sowie alle installierten AddOns.
Mittels eines zurückgespielten Backups kann also schnell wieder ein funktionierender Zustand hergestellt werden.

Backups sollten also regelmäßig - mindestens jedoch vor und nach größeren Änderungen - durchgeführt werden.

# Backup
## Manuelles Backup in der WebUI

1. In der WebUI anmelden
2. Zu _Einstellungen -> Systemsteuerung -> Sicherheit_ navigieren
3. Auf den Button `Backup erstellen` klicken

   Die RaspberryMatic wird nun je nach Backup-Größe und Hardware einige Sekunden bis etliche Minuten brauchen, um im Hintergrund das Backup zu erstellen.
   Die WebUI / den Browser-Tab solange nicht verlassen
4. Wenn das Backup erstellt wurde, bietet es der Browser zum Download an und man kann es sicher verwahren

## Manuelles Backup via Konsole (SSH)

Hier sollte vorher entweder ein USB-Stick mit einem unterstützten Dateisystem eingesteckt sein oder anderweitig ein Backup-Speicher gemounted sein (z.B. ein NAS via NFS)

1. Wenn noch nicht geschehen SSH über die WebUI _Einstellungen -> Systemsteuerung -> Sicherheit_ aktivieren und ein Passwort setzen
2. Anmelden als Benutzer `root` per SSH oder direkt auf der Konsole
3. Mit folgendem Befehl kann ein Backup zum gemounteten Ziel erstellt werden:

   ````/bin/createBackup.sh <BACKUPDIR>````

   Wobei `<BACKUPDIR>` ersetzt werden muss durch den eigentlichen Pfad, z.B. `/mnt/usb0`.

## Automatisches Backup auf einen angeschlossenen USB-Stick

Ist ein USB-Stick an der RaspberryMatic angeschlossen (und mit einem unterstützten Dateisystem formatiert wie FAT32, EXT4 oder F2FS) wird automatisch jede Nacht ein Backup auf dem Stick erstellt.

# Restore / Wiederherstellung

## Restore via WebUI

1. In der WebUI anmelden
2. Zu _Einstellungen -> Systemsteuerung -> Sicherheit_ navigieren
3. Im Bereich `Backup-Verwaltung` über den Button `Durchsuchen` die gewünschte Backup-Datei auswählen
4. Durch Klick auf `Backup einspielen` den Restore-Prozess beginnen, es dauert nun einen Moment bis das Backup zur RaspberryMatic übertragen wurde
   1. Hat man einen eigenen Sicherheitsschlüssel vergeben, muss dieser nun eingegeben werden!
5. Ein Klick auf `System-Backup einspielen` startet die RaspberryMatic neu und übernimmt das zuvor ausgewählte Backup.

## Restore via Konsole (SSH)

Die Backup-Datei muss dafür entweder vorher z.B. per SCP auf die RaspberryMatic kopiert werden oder auf einem direkt angeschlossenen Datenträger wie z.B. einem USB-Stick vorhanden sein.

1. Via SSH-Zugang (Nutzer: `root`) einloggen
2. Folgenden Befehl ausführen:
   ````/bin/restoreBackup.sh <PFAD_ZUM_BACKUP>````
   also z.B. `/bin/restoreBackup.sh /mnt/usb0/raspberrymatic-3.51.6.20200621-2020-07-22-0110.sbk` für ein Backup vom angeschlossenen USB-Stick.
3. Nach erfolgtem Restore einen Neustart über das Kommando `reboot` durchführen