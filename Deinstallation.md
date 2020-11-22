Da es sich bei RaspberryMatic um ein ganzheitliches Betriebssystem handelt, kann es nicht im klassischen Sinne "deinstalliert" werden. Stattdessen muss mit geeigneten Methoden der Datenträger auf dem RaspberryMatic installiert wurde entfernt/formatiert und ggf. durch das vorherige/originale Betriebssystem wieder ersetzt werden. Hierbei gilt natürlich zu beachten, das man vor solch einer "Deinstallation" von RaspberryMatic vorher ein entsprechendes [System-Backup](Administration#backup--restore) anlegen sollte, falls man zu einem späteren Zeitpunkt wieder zu RaspberryMatic zurückwechseln oder dieses Backup in einem anderen System weiterverwenden möchte.

Im Folgenden soll individuell auf die jeweilige Platform/Hardware eingegangen werden von der man RaspberryMatic deinstallieren möchte.

## CCU3 Hardware

Möchte man gerne von RaspberryMatic wieder zur originalen CCU3 Firmware der Firma eQ3 zurückgehen, so sollte man wie folgt vorgehen:

1. Ein [System-Backup](Administration#backup--restore) der aktuellen RaspberryMatic Konfiguration durchführen.
2. Die CCU3 herunterfahren, demontieren und die SD-Karte entfernen.
3. Das von folgender URL zur Verfügung gestellte CCU3-Grund-Image herunterladen: https://raspberrymatic.de/ccu3-3.0.16.img.zip
4. Das heruntergeladene Image nun mit geeigneten "Imaging-Tools" wie z.B. Etcher (https://www.balena.io/etcher/) auf die SD-Karte flashen
5. Die CCU3 wieder zusammenbauen und starten, dann booten lassen und im Grundsystem die zum aktuellen Backup kompatible CCU3 Firmwareversion installieren lassen.
6. Dann das unter Punkt (1) erstellte Backup zurückspielen. Hierbei gilt zu beachten, das zur Zeit des Einspielens des Backups die installierte CCU3 Firmwareversion gleich oder größer als die der zurvor unter RaspberryMatic installierten sein muss.

Danach sollte die CCU3 wieder normal hochfahren und die Konfigurationsdaten der vorher installierten RaspberryMatic Version beinhalten.

## Einplatinencomputer (ELV-Charly/RaspberryPi, ASUS Tinkerboard)

Um RaspberryMatic von einer Einplatinencomputerinstallation wie RaspberryPi/Tinkerboard oder ELV-Charly zu entfernen muss man lediglich die SD-Karte entfernen und auf diese ein anderes Betriebssystem installieren. Sollte das System, wie z.B. das Tinkerboard, über eine eingebaute eMMC verfügen so muss man hierbei statt der SD Karte diese mit einem anderen Betriebssystem bespielen um RaspberryMatic zu deinstallieren.

## IntelNUC

Wenn man ein intelNUC-basiertes RaspberryMatic einsetzt, so kann zur Deinstallation das genutzte Datenträgermedium mit dem neu gewünschten Betriebssystem überspielen.

## Virtuelle Appliance (OVA)

Zur "Deinstallation" von RaspberryMatic kann die genutzte virtuelle Maschine einfach gelöscht oder mit einem anderen Betriebssystem installiert werden.