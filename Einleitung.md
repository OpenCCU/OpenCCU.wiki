Bei _RaspberryMatic_ handelt es sich um ein alternatives, OpenSource-basiertes Betriebssystem für die kommerziell entwickelten _CCU3_ bzw. _ELV-Charly_ Zentralen zur Nutzung von HomeMatic/BidCos-RF bzw. homematicIP Hardware der Firmengruppe eQ3/ELV. RaspberryMatic hat sich zum Ziel gesetzt nicht nur den kompletten Funktionsumfang einer sogn. _HomeMatic CCU SmartHome-Zentrale_ für eine Cloudfreie Nutzung von HomeMatic Geräten für frei erhältliche Single-Board-Computern (SBC) wie z.B. den RaspberryPi, ASUS Tinkerboard oder aber auch als virtualisierte Variante für moderne Virtualisierungsumgebungen (z.B. vmWare ESXi, Proxmox, VirtualBox) nutzbar zu machen. Es hat sich auch zum Ziel gesetzt auf verschiedenen Ebenen (WebUI, Linux-Betriebsystem, etc.) Verbesserungen bzw. Bugfixes mitzubringen die in der originalen CCU Firmware von eQ3/ELV (noch) nicht vorhanden sind.

Für die Kommunikation mit HomeMatic Geräten macht sich RaspberryMatic zu nutze, dass es seit einigen Jahren von eQ3/ELV neben USB-basierter Funk/Kommunikationshardware (HmIP-RFUSB, HM-CFG-USB) auch GPIO-basierte Funkmodule (RPI-RF-MOD, HM-MOD-RPI-PCB) gibt, die direkt auf die GPIO Schnittstelle eines SBC gesteckt werden kann und zur Kommunikation mit BidCos-RF (HmRF) und/oder homematicIP (HmIP) Komponenten genutzt werden kann. Des Weiteren können diese auch mittels geeigneter GPIO Adapterplatinen wie z.B. HB-RF-USB mittels USB angeschlossen werden und erlauben somit auch den Einsatz als virtuelle Maschine unter einer Virtualisierungsumgebung wie vmWare ESXi.

RaspberryMatic wird in Form kompletter Images (*.img bzw. *.ova) verteilt die mit geeigneten Tools (z.B. Etcher) auf eine microSD Karte, USB-Stick/Festplatte, eMMC oder aber auch als komplette virtuelle Maschine genutzt werden kann und somit als eigenständiges Betriebssystem für die Kommunikation/Steuerung/Konfiguration von HomeMatic-Komponenten zum Einsatz kommt. Es verfolgt den Ansatz einer komplett eigenständigen Distribution und benötigt keinerlei Host-Betriebssystem wie z.B. Raspbian/Debian. Dies bringt eine Reihe von Vorteilen mit sich die die Stabilität und Performance erhöht – hat jedoch auch den Nachteil das Drittsoftware (wie z.B. ioBroker, apache, mysql, etc.) nur über das integrierte "CCU-Addon" System auf dem selben System betrieben werden kann. Insofern hat RaspberryMatic den Anspruch ein vollwertiger Betriebssystemersatz einer CCU-Zentrale zu sein und nicht ein bereits existierendes Linux-System um die Funktionalität einer CCU-Zentrale zu erweitern.

## Vorraussetzungen

RaspberryMatic lässt sich momentan auf folgender, kommerziell erhältlicher Kompletthardware (Rechner + HomeMatic-Kommunikationsmodul) installieren:

* CCU3
* ELV-Charly

oder auf folgender selbst zusammengestellter SBC/Kommunikations Hardware- bzw. unter folgenden Virtualisierungsumgebungen installieren:

1. Hardware/Virtualisierungsumgebung:
    * _Hardware_:
      * RaspberryPi
      * ASUS Tinkerboard

    * _Virtualisierungsumgebung_:
      * vmWare ESXi 6.x
      * Proxmox Virtual Environment 6.0.4
      * Oracle VirtualBox 6.0
      * Synology Virtual Machine Manager 2.5.0
      * QNAP VirtualizationStation 3
      * vmWare Workstation Player 15.5.0
      * QEmu 4.0.0

2. Um die Funk- bzw. Wired Kommunikation mit HomeMatic/BidCos-RF/homematicIP bzw. HomeMatic-Wired/homematicIP-Wired Geräten der Firma eQ3/ELV zu ermöglichen muss eine oder mehrere Funk/Wired-Access-Hardware an die ausgewählte Hardware/Virtualisierungsumgebung angeschlossen werden:

|  | | HomeMatic<br/>BidCos-RF | homematicIP | HomeMatic-Wired | homematicIP-Wired | Bemerkung
| ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: | :---------------: |
| [RPI-RF-MOD](https://www.elv.de/homematic-funk-modulplatine-fuer-raspberry-pi-3-rpi-rf-mod-komplettbausatz.html) | GPIO Radio Module HAT | :heavy_check_mark: | :heavy_check_mark: |
| [HM-MOD-RPI-PCB](http://www.elv.de/homematic-funkmodul-fuer-raspberry-pi-bausatz.html)<br/>([Installation](https://www.youtube.com/watch?v=xtzXsvOLa_Y)) | GPIO Radio Module HAT | :heavy_check_mark: | :heavy_check_mark: |
| [HB-RF-USB](https://github.com/alexreinert/PCB/tree/master/HB-RF-USB)<br/> ([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=69&t=47691#p477528)) | USB Radio Module Adapter PCB | :heavy_check_mark: | :heavy_check_mark: | | | RPI-RF-MOD /<br/>HM-MOD-RPI-PCB notwendig |
| [HmIP-RFUSB](https://www.elv.de/elv-homematic-ip-rf-usb-stick-hmip-rfusb-fuer-alternative-steuerungsplattformen-arr-bausatz.html) | USB Radio Module Stick | | :heavy_check_mark: |
| [HM-CFG-USB-2](https://wiki.fhem.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter) | USB Radio Module Stick | :heavy_check_mark: |
| [HM-LGW-O-TW-W-EU](https://www.elv.de/homematic-funk-lan-gateway.html) | LAN RF-Gateway | :heavy_check_mark: |
| [HMW-LGW-O-DR-GS-EU](https://www.elv.de/homematic-rs485-gateway-1.html) | LAN Wired-Gateway |  | | :heavy_check_mark: |
| [HmIPW-DRAP](https://www.elv.de/homematic-ip-wired-access-point.html) | LAN HmIP-Wired Access Point | | | | :heavy_check_mark: | RPI-RF-MOD notwendig |

3. Eine microSD/USB-Stick/SSD/eMMC oder virtuelle Festplattengröße von minimal 4 GB.
