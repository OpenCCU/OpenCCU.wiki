<img src="images/lxc/lxc-step0.png" width="400px" align="right">

Möchte man als Virtualisierungslösung auf [Linux Containers (LXC)](https://linuxcontainers.org) um darüber auf einem bereits bestehenden Debian-basierten Linux System (Debian, Ubuntu, RaspberryPiOS, Armbian, etc.) RaspberryMatic als nativen leichtgewichtigen Linux Container zu betreiben, kann man mit dem folgenden Schritten eine Installation eines solchen LXC-basierten RaspberryMatic Systems vornehmen. Hierbei kann im Folgenden dann eine teilautomatische Installation vorgenommen werden.

> [!NOTE]
Bei der Nutzung von LXC im Kontext einer RaspberryMatic/CCU gilt zu beachten, dass im Gegensatz zu einer virtuellen Maschine z.B. unter [Proxmox VE](Installation-Proxmox-VE) oder mittels [QEmu/KVM](Installation-QEmu) auf dem jeweiligen Host-System (d.h. auf dem System auf dem man LXC betreibt) für den Betrieb eines solchen RaspberryMatic LXC gewisse Zusatzpakete und Modifikationen vorgenommen werden müssen um auf die notwendige Homematic Funkmodulhardware (z.B. `RPI-RF-MOD`, `HmIP-RFUSB`, etc.) zugreifen zu können. Zwar können diese Zusatzpakete/Modifikationen später wieder komplett zurückgenommen werden. Auf Grund dieser Abhängigkeiten zu notwendigen Paketen des Host-Systems können im späteren Verlauf (ggf. bei OS-Updates des Host-Systems) es später zu Problemen kommen. Solche Host-Updates sollten also immer mit dem Wissen durchgeführt werden, dass diese ggf. Auswirkungen auf die Funktion des RaspberryMatic LXC Container haben kann.

## Voraussetzungen

Um ein RaspberryMatic LXC Container auf seinem bereits bestehenden Linux System betreiben zu können, müssen auf diesem (dem sogenannten "Host") vor der eigentlichen Installation gewisse Voraussetzungen erfüllt sein bzw. gewisse Vorkehrungen getroffen sein damit der in Betrieb zu nehmende RaspberryMatic LXC dann auch korrekt funktioniert:

1. 

## Installation