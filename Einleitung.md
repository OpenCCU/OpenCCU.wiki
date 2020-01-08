Bei _RaspberryMatic_ handelt es sich um ein alternatives, OpenSource-basiertes Betriebssystem für die kommerziell entwickelten _CCU3_ bzw. _ELV-Charly_ Zentralen zur Nutzung von HomeMatic/BidCos-RF bzw. homematicIP Hardware der Firmengruppe eQ3/ELV. RaspberryMatic hat sich zum Ziel gesetzt nicht nur den kompletten Funktionsumfang einer sogn. _HomeMatic CCU SmartHome-Zentrale_ für eine Cloudfreie Nutzung von HomeMatic Geräten für frei erhältliche Single-Board-Computern (SBC) wie z.B. den RaspberryPi, ASUS Tinkerboard oder aber auch als virtualisierte Variante für moderne Virtualisierungsumgebungen (z.B. vmWare ESXi, Proxmox, VirtualBox) nutzbar zu machen. Es hat sich auch zum Ziel gesetzt auf verschiedenen Ebenen (WebUI, Linux-Betriebsystem, etc.) Verbesserungen bzw. Bugfixes mitzubringen die in der originalen CCU Firmware von eQ3/ELV (noch) nicht vorhanden sind.

Für die Kommunikation mit HomeMatic Geräten macht sich RaspberryMatic zu nutze, dass es seit einigen Jahren von eQ3/ELV neben USB-basierter Funk/Kommunikationshardware (HmIP-RFUSB, HM-CFG-USB) auch GPIO-basierte Funkmodule (RPI-RF-MOD, HM-MOD-RPI-PCB) gibt, die direkt auf die GPIO Schnittstelle eines SBC gesteckt werden kann und zur Kommunikation mit BidCos-RF (HmRF) und/oder homematicIP (HmIP) Komponenten genutzt werden kann. Des Weiteren können diese auch mittels geeigneter GPIO Adapterplatinen wie z.B. HB-RF-USB mittels USB angeschlossen werden und erlauben somit auch den Einsatz als virtuelle Maschine unter einer Virtualisierungsumgebung wie vmWare ESXi.

RaspberryMatic wird in Form kompletter Images (*.img bzw. *.ova) verteilt die mit geeigneten Tools (z.B. Etcher) auf eine microSD Karte, USB-Stick/Festplatte, eMMC oder aber auch als komplette virtuelle Maschine genutzt werden kann und somit als eigenständiges Betriebssystem für die Kommunikation/Steuerung/Konfiguration von HomeMatic-Komponenten zum Einsatz kommt. Es verfolgt den Ansatz einer komplett eigenständigen Distribution und benötigt keinerlei Host-Betriebssystem wie z.B. Raspbian/Debian. Dies bringt eine Reihe von Vorteilen mit sich die die Stabilität und Performance erhöht – hat jedoch auch den Nachteil das Drittsoftware (wie z.B. ioBroker, apache, mysql, etc.) nur über das integrierte "CCU-Addon" System auf dem selben System betrieben werden kann. Insofern hat RaspberryMatic den Anspruch ein vollwertiger Betriebssystemersatz einer CCU-Zentrale zu sein und nicht ein bereits existierendes Linux-System um die Funktionalität einer CCU-Zentrale zu erweitern.

## Vorraussetzungen

RaspberryMatic lässt sich momentan auf folgenden Hardware- bzw. Virtualisierungsplattformen nutzen:

Hardware:
* CCU3 / ELV-Charly
* RaspberryPi
* ASUS Tinkerboard

Virtualisierungsplattformen:
* vmWare ESXi
* Proxmox VE
* VirtualBox