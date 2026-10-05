Bei _OpenCCU_ (ehemals _RaspberryMatic_, siehe [Projekthistorie](Sonstiges#projekthistorie)) handelt es sich um ein alternatives, Open-Source-basiertes Betriebssystem zur cloudfreien Nutzung von HomeMatic/BidCos-RF bzw. Homematic IP Hardware der Firmengruppe eQ-3/ELV. OpenCCU hat sich zum Ziel gesetzt, den kompletten Funktionsumfang einer _HomeMatic CCU Smart-Home-Zentrale_ nicht nur auf den kommerziell erhältlichen Zentralen _CCU3_ bzw. _ELV-Charly_, sondern auch auf frei erhältlichen Single-Board-Computern (SBC) wie z. B. Raspberry Pi, ODROID oder ASUS Tinker Board 2, auf generischen x86_64/aarch64-Systemen, als virtuelle Maschine in modernen Virtualisierungsumgebungen (z. B. Proxmox VE, VirtualBox, VMware ESXi), als Container (Docker/OCI, LXC, Kubernetes) oder als App innerhalb von Home Assistant nutzbar zu machen. Des Weiteren bringt es auf verschiedenen Ebenen (WebUI, Linux-Betriebssystem, etc.) Verbesserungen bzw. Bugfixes mit, welche in der originalen CCU3-Firmware von eQ-3/ELV (noch) nicht vorhanden sind.

Für die Kommunikation mit Homematic / Homematic IP Geräten macht sich OpenCCU zunutze, dass es von eQ-3/ELV neben USB-basierter Funk/Kommunikationshardware (`HmIP-RFUSB`, `HM-CFG-USB-2`) auch GPIO-basierte Funkmodule (`RPI-RF-MOD`, `HM-MOD-RPI-PCB`) gibt, die direkt auf die GPIO-Schnittstelle eines SBC gesteckt werden können und zur Kommunikation mit BidCos-RF/HomeMatic (HmRF) und/oder Homematic IP (HmIP) Komponenten genutzt werden können. Des Weiteren können diese auch mittels geeigneter Adapterplatinen wie z. B. `HB-RF-USB`/`HB-RF-USB-2` via USB oder via Ethernet/LAN (`HB-RF-ETH`) betrieben werden und erlauben somit auch den Einsatz als virtuelle Maschine unter einer Virtualisierungsumgebung wie Proxmox VE, als Container innerhalb eines bereits bestehenden Betriebssystems wie Raspberry Pi OS oder als App innerhalb von Home Assistant.

OpenCCU wird in Form kompletter Images (`*.zip` mit enthaltenem `*.img` bzw. `*.ova`) verteilt, die mit geeigneten Tools (z. B. [Raspberry Pi Imager](https://www.raspberrypi.com/software/), in dem OpenCCU direkt auswählbar ist) auf eine microSD-Karte, einen USB-Stick, eine SSD oder eMMC geschrieben bzw. als komplette virtuelle Maschine importiert werden. Für den Umstieg einer CCU3 steht zusätzlich ein eigenes Firmware-Paket (`*-ccu3.tgz`) zur Verfügung, für den Container-Betrieb entsprechende Container-Images (`ghcr.io/openccu/openccu`). In der Image- bzw. VM-Variante verfolgt OpenCCU den Ansatz einer komplett eigenständigen Distribution und benötigt keinerlei Host-Betriebssystem wie z. B. Raspberry Pi OS/Debian. Dies bringt eine Reihe von Vorteilen mit sich, die die Stabilität und Performance erhöhen – hat jedoch auch den Nachteil, dass Drittsoftware (wie z. B. ioBroker, Apache, MySQL, etc.) nur über das integrierte „CCU-Addon“-System auf demselben System betrieben werden kann. Insofern hat OpenCCU den Anspruch, ein vollwertiger Betriebssystemersatz einer CCU-Zentrale zu sein und nicht ein bereits existierendes Linux-System um die Funktionalität einer CCU-Zentrale zu erweitern. Lediglich in den Container-Varianten (Docker/OCI, LXC, Kubernetes, Home Assistant) läuft OpenCCU auf einem bestehenden Host-System, das dann u. a. die notwendigen Kernel-Module für die Funkmodule bereitstellt.

## Release-Varianten

OpenCCU wird in zwei Varianten bereitgestellt:

* **OpenCCU** (_Short Term Support_, STS): erscheint ca. monatlich unter [Releases](https://github.com/OpenCCU/OpenCCU/releases), enthält jeweils alle Neuerungen sowie Fehlerbehebungen und steht für sämtliche unterstützten Plattformen zur Verfügung.
* **OpenCCU-LTS** (_Long Term Support_): erscheint 2–3 Mal pro Jahr im Repository [homematicip/OpenCCU-LTS](https://github.com/homematicip/OpenCCU-LTS), enthält nur ausgewählte, risikoarme Änderungen und richtet sich an Nutzer einer _CCU3_ bzw. _ELV-Charly_, die möglichst konservative Updates bevorzugen.

Die CCU-Basiskomponenten (z. B. ReGaHss, HMIPServer, rfd, hs485d sowie die WebUI) bezieht OpenCCU seit Version 3.89.9 aus [OpenCCU-Base](https://github.com/OpenCCU/OpenCCU-Base), dem offiziellen Fork von [homematicip/OpenCCU-Base](https://github.com/homematicip/OpenCCU-Base), in den der Hersteller eQ-3 seine Aktualisierungen einpflegt. Wesentliche Teile wie rfd, hs485d oder die WebUI stehen damit im Quellcode zur Verfügung; ReGaHss und HMIPServer werden weiterhin unverändert als Binärdateien von eQ-3 übernommen.

## Voraussetzungen

OpenCCU lässt sich auf folgender, kommerziell erhältlicher Kompletthardware (Rechner + HomeMatic-Kommunikationsmodul) installieren:

* [CCU3](Installation-CCU3)
* [ELV-Charly](Installation-ELV-Charly)

oder auf folgender selbst zusammengestellter SBC/Kommunikationshardware bzw. unter folgenden Virtualisierungsumgebungen installieren:

1. Hardware/Virtualisierungsumgebung:
    * _Hardware_:
      * [Raspberry Pi](Installation-RaspberryPi) – Raspberry Pi 5, Raspberry Pi 4/400/CM4, Raspberry Pi 3/3+/3 A+/CM3 sowie Raspberry Pi Zero 2 W
      * [Hardkernel ODROID](Installation-ODROID) – ODROID-N2/N2+, ODROID-C4, ODROID-C2
      * [ASUS Tinker Board 2/2S](Installation-Tinkerboard2)
      * [Generic x86_64](Installation-Generic-x86_64) – handelsübliche x86_64-Systeme (z. B. Intel NUC) mit UEFI-Boot
      * [Generic aarch64](Installation-Generic-x86_64) – handelsübliche ARM64-Systeme mit UEFI-Boot

    * _Virtualisierungsumgebung_:
      * [Proxmox Virtual Environment](Installation-Proxmox-VE)
      * [Home Assistant App](Installation-HomeAssistant)
      * [Docker Container (OCI)](Installation-Docker-OCI)
      * [Linux Container (LXC)](Installation-LXC)
      * [QEMU/KVM](Installation-QEmu)
      * [Kubernetes/K8s](Installation-Kubernetes)
      * [Synology Virtual Machine Manager](Installation-Synology-VMM)
      * [QNAP Virtualization Station](Installation-QNAP-VirtualizationStation)
      * [Unraid](Installation-UNRAID)
      * [XCP-ng/XenServer](Installation-XCPng)
      * [Oracle VirtualBox](Installation-VirtualBox)
      * [VMware ESXi](Installation-vmWare-ESXi)
      * [VMware Workstation Player](Installation-vmWare-Workstation-Player)
      * [Hyper-V](Installation-HyperV)

    > **Hinweis:** Seit Version 3.87.6.20260313 wird OpenCCU ausschließlich als 64-Bit-System bereitgestellt. Container-Varianten (Docker/OCI, LXC, Kubernetes, Home Assistant) stehen daher nur noch für **amd64**- und **arm64**-Hosts zur Verfügung. Nicht mehr unterstützt werden:
    > * Raspberry Pi 1, Raspberry Pi Zero/Zero W und Raspberry Pi 2 (letzte unterstützte Version: 3.85.7.20260131)
    > * [ASUS Tinker Board/Tinker Board S](Installation-Tinkerboard) (Nachfolger: ASUS Tinker Board 2/2S)

2. Eine microSD-Karte, ein USB-Stick, eine SSD bzw. ein eMMC-Speicher mit mindestens 8 GB bzw. bei virtuellen Maschinen eine virtuelle Festplatte mit mindestens 6 GB (empfohlen: 8 GB). Speichermedien mit nur 4 GB reichen seit Version 3.87.6.20260509 (2 GB großes Root-Dateisystem) nicht mehr aus.
3. Mindestens 1 GB Arbeitsspeicher (absolutes Minimum), empfohlen sind 2 GB oder mehr.
4. Um die Kommunikation mit HomeMatic/BidCos-RF/Homematic IP bzw. HomeMatic-Wired/Homematic IP-Wired Geräten der Firma eQ-3/ELV zu ermöglichen, muss eine oder eine Kombination der folgenden Funk/Wired-Access-Hardware zum Einsatz kommen:

   **RF-/Funkmodule:**

   |  | | HomeMatic<br/>Funk | Homematic IP<br/>Funk | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | __Empfohlen:__ | | | | |
   | [RPI-RF-MOD](https://de.elv.com/p/elv-bausatz-smart-home-funk-modulplatine-fuer-raspberry-pi-3-b-rpi-rf-mod-P152941/) | GPIO Radio Module HAT | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ HmIPW-DRAP`</sub> |
   | [HmIP-RFUSB](https://de.elv.com/p/elv-arr-bausatz-homematic-ip-rf-usb-stick-fuer-alternative-steuerungsplattformen-hmip-rfusb-P152306/) | USB Radio Module Stick | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ HmIPW-DRAP`</sub> |
   | __Limitierte Funktionalität:__ | | | | |
   | [HM-MOD-RPI-PCB](https://de.elv.com/p/elv-bausatz-homematic-ip-funkmodul-fuer-raspberry-pi-hm-mod-rpi-pcb-P142141/)<br/><sub>(nicht mehr empfohlen)</sub> | GPIO Radio Module HAT | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | HmIP-RFUSB-TK<br/><sub>_Telekom OEM Version_</sub><sup>1)</sup> | USB Radio Module Stick | :x: | :white_check_mark: | :x: | :x: |
   | [HM-CFG-USB-2](https://wiki.fhem.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter)<br/><sub>(nicht mehr verfügbar)</sub> | USB Radio Module Stick | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | __Nicht nutzbar:__ | | | | |
   | PB-HULIP/TRXC2-USB<br/><sub>(unsupported! [see here](https://homematic-forum.de/forum/viewtopic.php?f=65&t=68238))</sub> | USB Radio Module Stick | :x: | :x: | :x: | :x: |
   | PB-HUL/HB-OCCU-USB<br/><sub>(unsupported! [see here](https://homematic-forum.de/forum/viewtopic.php?f=65&t=68238))</sub> | USB Radio Module Stick | :x: | :x: | :x: | :x: |

   <sup>1)</sup> Beim Betrieb in einem Container (Docker/OCI, LXC) wird auf dem Host-System mindestens `pivccu-modules-dkms` 1.0.88 (`generic_raw_uart` 1.32), bei der Home Assistant App mindestens Home Assistant OS 17.1 benötigt.

   **USB/LAN Adapter Platinen (für RPI-RF-MOD / HM-MOD-RPI-PCB):**

   |  | | HomeMatic<br/>Funk | Homematic IP<br/>Funk | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | __Empfohlen:__ | | | | |
   | [HB-RF-USB-2](https://www.viopcb.de/produkt/bausatz-hb-rf-usb-2/)<br/><sub>([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=76&t=58988#p583815))</sub> | USB Radio Module Adapter | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`+ HmIPW-DRAP`</sub> |
   | [HB-RF-ETH](https://www.viopcb.de/produkt/bausatz-hb-rf-eth-mit-poe/)<br/><sub>([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=76&t=60150))</sub> | LAN Radio Module Adapter | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`+ HmIPW-DRAP`</sub> |
   | __Unterstützt:__ | | | | |
   | [HB-RF-USB](https://smartkram.de/produkt/platine-hb-rf-usb-tk/)<br/><sub>([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=69&t=47691#p477528))</sub> | USB Radio Module Adapter | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`+ HmIPW-DRAP`</sub> |

   **Wired/RS485 LAN/Access-Gateway:**

   |  | | HomeMatic<br/>Funk | Homematic IP<br/>Funk | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | [HmIPW-DRAP](https://de.elv.com/p/homematic-ip-wired-smart-home-access-point-hmipw-drap-vde-zertifiziert-P152465/)<sup>2)</sup> | LAN Wired Access Point | :x: | :x: | :x: | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`/ HmIP-RFUSB`</sub> |
   | [HMW-LGW](https://de.elv.com/p/homematic-wired-rs485-lan-gateway-hutschienenmontage-hmw-lgw-o-dr-gs-eu-P103755) | LAN Wired-Gateway | :x: | :x: | :white_check_mark: | :x: |

   **RF-/Funk LAN/Access-Gateway/Repeater:**

   |  | | HomeMatic<br/>Funk | Homematic IP<br/>Funk | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | [HmIP-HAP](https://de.elv.com/p/homematic-ip-smart-home-access-point-hmip-hap-P140887/)<sup>2)</sup> | LAN HmIP Access Point | :x: | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`/ HmIP-RFUSB`</sub> | :x: | :x: |
   | [HM-LGW](https://de.elv.com/p/homematic-funk-lan-gateway-hm-lgw-o-tw-w-eu-fuer-smart-home-hausautomation-P104029/) | LAN RF-Gateway | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW` | :x: |
   | __Nicht mehr käuflich verfügbar:__ | | | | |
   | [HM-CFG-LAN](https://wiki.fhem.de/wiki/HM-CFG-LAN_LAN_Konfigurations-Adapter)<br/><sub>(nur mit FW 0.965)</sub> | LAN RF-Gateway | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | [HM-Sys-sRP-Pl](https://wiki.fhem.de/wiki/HM-Sys-sRP-Pl_Funk-Zwischenstecker_Repeater) | HomeMatic-RF Repeater | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | __Nicht nutzbar:__ | | | | |
   | [HmIP-WLAN-HAP](https://de.elv.com/p/homematic-ip-smart-home-wlan-access-point-hmip-wlan-hap-P153663/) | WLAN HmIP Access Point | :x: | :x: | :x: | :x: |

   <sup>2)</sup> Bei Nutzung der [Home Assistant App](Installation-HomeAssistant) ist für `HmIP-HAP` bzw. `HmIPW-DRAP` zusätzlich die App „OpenCCU HAP/DRAP-Helper“ erforderlich.

5. Empfohlen: eine zuverlässige Systemzeit direkt beim Systemstart. Das `RPI-RF-MOD` verfügt hierfür über eine eingebaute Echtzeituhr (RTC); in allen anderen Konstellationen sollte beim Start eine NTP-Zeitquelle erreichbar sein oder ein RTC-Modul (siehe [Features](#verbesserte-hardwareintegration)) genutzt werden, da einige Homematic IP Funktionen eine korrekte Systemzeit voraussetzen.

Welche HomeMatic- und Homematic IP-Geräte von OpenCCU unterstützt werden, zeigt die Liste der [unterstützten Geräte](Unterstützte-Geräte).

## Features

OpenCCU ist systembedingt zu der Betriebssystemsoftware einer CCU-Zentrale der Firma eQ-3/ELV (CCU3) mit gleichem Versionsstand 100% kompatibel. Dies bedeutet, dass nicht nur dieselben Homematic / Homematic IP Geräte angelernt/genutzt werden können, auch verhält sich OpenCCU in puncto Funktionalität und WebUI vollkommen kompatibel. Des Weiteren kann die komplette Konfiguration (Backup) zwischen der Standard-Betriebssystemsoftware von eQ-3/ELV und OpenCCU ausgetauscht werden, sodass ein Wechsel zwischen den beiden Betriebssystemen jederzeit möglich ist.

Darüber hinaus bringt OpenCCU jedoch eine ganze Reihe von Verbesserungen/Erweiterungen, neuen Features und teilweise bereits integrierten Bugfixes mit sich, die entweder _noch_ nicht in die originale CCU-Firmware der Firma eQ-3/ELV übernommen wurden oder aus kommerzieller Sicht nicht übernommen werden sollen.

Ein Auszug dieser teilweise exklusiven Features, die OpenCCU gegenüber einer CCU3-Zentrale mit sich bringt:

### Verbesserte Hardwareintegration
  * Lauffähig auf aktuellen Single-Board-Computern (Raspberry Pi 3/4/5, ODROID, ASUS Tinker Board 2/2S) sowie generischen x86_64/aarch64-Systemen (siehe [Voraussetzungen](#voraussetzungen)).
  * Kann als virtuelle Maschine unter Virtualisierungsumgebungen wie Proxmox VE, VMware ESXi, VirtualBox, Synology VMM, etc., als Container (Docker/OCI, LXC, Kubernetes) oder als Home Assistant App betrieben werden. Für Proxmox VE/QEMU und XCP-ng sind die jeweiligen Gast-Agenten bereits integriert.
  * Nutzung der Onboard-LEDs zur Darstellung des Gesundheitsstatus des laufenden Systems, sodass die grüne LED im Normalzustand im Rhythmus der Systemauslastung blinkt und die rote LED beim Hochfahren regelmäßig blinkt bzw. im Betrieb Zugriffe auf den Datenträger anzeigt.
  * Entgegen der Standard-CCU können mit OpenCCU mehrere angeschlossene Funkmodule zu einem System kombiniert werden. So kann z. B. ein `HmIP-RFUSB` zusammen mit einem `HM-CFG-USB-2` betrieben werden, um jeweils Homematic IP und HomeMatic/BidCos-RF Geräte anzusteuern und damit auch ein optimiertes DutyCycle-Verhalten zu gewährleisten.
  * Eine OpenCCU-Zentrale kann auch in Kombination mit einem `HM-MOD-RPI-PCB`, `RPI-RF-MOD` oder `HmIP-RFUSB` Funkmodul zu einem reinen LAN-Gateway (`HM-LGW-O-TW-W-EU`) umgewandelt werden, sodass dieses als zusätzliches LAN-Gateway für die HomeMatic/BidCos-RF Kommunikation mit einem Haupt-CCU-System genutzt werden kann.
  * Unterstützung, um OpenCCU auch komplett ohne GPIO/USB-Funkmodul zu betreiben und als reine LAN-basierte Haupt-CCU zu verwenden und somit mit BidCos-RF LAN-Gateways (`HM-LGW-O-TW-W-EU`) in einem Netzwerk zu betreiben.
  * Unterstützung, um das System auch von extern via USB angeschlossenen Geräten (USB-Stick, USB-SSD, etc.), von einer NVMe-SSD (Raspberry Pi 5) oder von einem internen eMMC-Speicher (z. B. ODROID) zu betreiben.
  * Mögliche WLAN/WiFi-Anbindung mittels der Onboard-WiFi-Funktionalität eines Raspberry Pi oder via extern angeschlossener USB-WLAN-Sticks.
  * Mögliche Bluetooth-Nutzung der Onboard-Bluetooth-Funktionalität eines Raspberry Pi oder via extern betriebener USB-Bluetooth-Sticks.
  * Möglichkeit des sogenannten „USB Gadget“-Betriebes, um einen Raspberry Pi 4/400/CM4 via USB-Kabel an ein anderes System anzuschließen (Linux/macOS/Windows) und dieses als Ethernet-Router zu verwenden.
  * Überwachung der Hardware (z. B. Unterspannung, CPU-Temperatur, Lebensdauer des eMMC-Speichers) inkl. WebUI-Alarmierung bei Problemen.
  * Nutzung eines komprimierten Swap-Speichers im Arbeitsspeicher (ZRAM) für Systeme mit wenig RAM.
  * Unterstützung für die Inbetriebnahme einer unterbrechungsfreien Stromversorgung (USV) via folgender Lösungen:
    * [Network UPS Tools (NUT)](https://networkupstools.org/) – um eine externe USV via USB oder Netzwerk (z. B. Synology NAS) anzubinden
    * GPIO-basierte USV-Systeme, die direkt auf den GPIO-Bus eines Raspberry Pi gesteckt werden:
      * [S.USV](https://s-usv.de/)
      * PiUSV+
      * [PiModules UPS PIco](https://pimodules.com/)
      * [StromPi2](https://joy-it.net/de/products/rb-StromPi2)
  * Unterstützung für folgende sogenannte _Hardware Attached on Top (HAT)_ Boards, die auf den GPIO eines Raspberry Pi gesteckt werden und folgende Zusatzfunktionalität bieten:
    * [PiDesktop](https://community.element14.com/products/devtools/product-pages/w/documents/22485/desktop-computer-kit-for-raspberry-pi) – Gehäuse mit HAT und separatem Power-Button und zusätzlicher RTC-Clock (PCF8563)
    * Argon ONE – Gehäuse mit Power-Button und temperaturgesteuertem Lüfter
    * Pimoroni Fan SHIM – temperaturgesteuerter Lüfter
    * PiFace Shim RTC – RealTimeClock (RTC) HAT für Raspberry Pi
    * [DS3231](https://thepihut.com/products/mini-rtc-module-for-raspberry-pi) – RealTimeClock (RTC) HAT für Raspberry Pi
    * [DS1307](https://thepihut.com/products/ds1307-rtc-module-with-battery-for-raspberry-pi) – RealTimeClock (RTC) HAT für Raspberry Pi

### Verbesserte Softwarekomponenten
  * Zusätzlich installierte Hilfsprogramme und Dienste, z. B.:
    * `wiringPi` – GPIO-Bibliothek sowie Tools, um direkt auf den GPIO-Bus zugreifen zu können (Raspberry Pi, ODROID).
    * `chrony` – Nutzung von Chrony statt ntpd als Haupt-NTP-Daemon.
    * `jq` – JSON-Parsing-Werkzeug
    * `ethtool` – Kommandozeilen-Tool, um zusätzliche Informationen über die Netzwerkanbindung zu erhalten
    * `f2fs` – F2FS-Dateisystem zur optimierten Nutzung von angebundenen Flash-basierten USB-Laufwerken.
    * `monit` – Überwachung aller wichtigen Systemdienste inkl. [WatchDog-Weboberfläche](Experten-Features#monit-watchdog-weboberfläche)
    * `tailscale` – integrierter Tailscale-VPN-Client für einen sicheren Fernzugriff
    * `net-snmp` – SNMP-Dienst zur Einbindung in Netzwerk-Monitoring-Systeme
    * `triggerAlarm.tcl` – erlaubt das nutzerspezifische Auslösen von WebUI-Alarmmeldungen
    * `updateAddonConfig.tcl` – vereinfachtes Tool zum Hinzufügen/Entfernen zusätzlicher Buttons in der WebUI-Systemsteuerung
  * Nutzung der jeweils aktuellsten Buildroot/Linux-Grundbetriebssystemversion für eine optimierte Systemsicherheit.
  * Nutzung des jeweils aktuellsten Linux-LTS-Kernels für eine verbesserte Systemintegration.

### Verbesserte WebUI-Funktionalitäten
Integration von inzwischen über 80 zusätzlichen Modifikationen an der WebUI, um die folgenden zusätzlichen Features/Verbesserungen zu erhalten:
  * Firmware-Updates können direkt aus der WebUI heraus heruntergeladen und installiert werden, ohne die Update-Datei vorher manuell herunterladen zu müssen.
  * Zusätzliche Systemsteuerungsseite „Erweiterte Einstellungen“, um verschiedene OpenCCU-spezifische Funktionen (z. B. Überwachung der Internetverbindung, LED-Steuerung, automatische Backups, HB-RF-ETH-Anbindung) direkt in der WebUI zu konfigurieren.
  * Einrichtung des integrierten Tailscale-VPN-Zugangs direkt über die WebUI-Systemsteuerung.
  * Anzeige verfügbarer Updates installierter CCU-Addons direkt auf der WebUI-Startseite.
  * Möglichkeit, die Servicemeldungen für ausgewählte Geräte komplett zu deaktivieren/verbergen. Dies erlaubt, nicht verwendete Geräte in eine Art „Ruhemodus“ zu versetzen, sodass diese nicht dauernd Servicemeldungen bis zu ihrer Wiederverwendung generieren.
  * Direkte Auflistung von wichtigen Statusmeldungen (z. B. „config pending“, „unreach“, etc.) innerhalb der WebUI-Geräteliste sowie direkte Darstellung der RSSI-Sende/Empfangswerte der angelernten funkbasierten Homematic / Homematic IP Geräte.
  * Zusätzliche Darstellung des Batterielevels und Ventilöffnungsgrades in der WebUI-Darstellung von Heizkörperventilaktoren (`HM-CC-RT-DN`, `HmIP-eTRV`).
  * Komplett redesignter, verbesserter Skript-Editor auf Basis von „CodeMirror“, welcher die folgenden Verbesserungen gegenüber dem rudimentären Skript-Editor der Standardsoftware mit sich bringt:
    * Anzeige der Zeilennummern
    * Syntax-Highlighting
    * integrierte, RegEx-basierte Suchen&Ersetzen-Funktion sowie Anzeige der Treffer via Scrollbalken
    * integrierte „command completion“, um beim Editieren von Skripten bereits Vorschläge für Funktionsnamen zu erhalten
    * klammerbasiertes Code-Folding zur besseren Strukturierung von Skripten
    * Klammer-Hervorhebungen, um die jeweilige öffnende/schließende Klammer in einem Code-Block während des Editierens hervorzuheben
    * automatisches Hinzufügen von schließenden Klammern zur Vermeidung von Syntaxfehlern
    * aktivierbarer Fullscreen-Modus, um größere Skripte innerhalb der WebUI in einer verbesserten Ansicht zu bearbeiten
    * Integration zusätzlicher Tastatur-Abkürzungen (z. B. `Ctrl-Q`: automatisches Folding/Unfolding)
  * Möglichkeit, in WebUI-Programmen in Bedingungen zusätzlich „gleich“- und „ungleich“-Vergleiche durchzuführen.
  * Möglichkeit, direkt von der WebUI aus einen erzwungenen Bootvorgang in das Recovery-System durchzuführen, ohne dass die Taste des Funkmoduls dafür gedrückt sein muss.
  * Integration von verbesserten Routinen für den Datei-Upload/Download größerer Dateien von/zur WebUI.
  * CCU-Addon-Pakete können ohne einen erzwungenen Neustart direkt von der WebUI aus installiert und genutzt werden.
  * Zusätzliche Anzeige der Anzahl vorher bereits durchgeführter Sicherheitsschlüsseländerungen (wenn diese Funktion aktiviert wurde).
  * Möglichkeit, alle als Nutzerfavoriten hinzugefügten Systemvariablen in der WebUI alphabetisch sortieren zu lassen.
  * Repariertes Browser-Cache-Handling, damit nach einem Firmware-Update nicht mehr ein manuelles Löschen des Browser-Caches notwendig ist.
  * Hinzugefügte „Apple-Touch“-Icons, um beim Hinzufügen der WebUI als iOS-Favorit auf einem iPad/iPhone ein entsprechendes Icon zu erhalten.
  * Integration verschiedener zentraler Bugfixes, die ansonsten an verschiedenen Stellen WebUI-Probleme mit genutzten Leerzeichen oder Sonderzeichen hervorrufen.
  * Systemvariablen können trotz einer vorherigen Zuordnung zu einem Gerät noch zusätzlich als Nutzerfavorit konfiguriert und entsprechend angezeigt werden.
  * Verschiedenste Layout/Ansichts-Verbesserungen bei sämtlichen Tabellenanzeigen innerhalb der WebUI.
  * Verbesserte bzw. beschleunigte Anzeigen der Sortierung bzw. Filterung in WebUI-Tabellenansichten.
  * Verbesserungen in der „DevConfig“-Erweiterung, sodass hier korrekterweise nun auch die RSSI-Werte von Homematic IP Geräten angezeigt werden.

### Verbesserte CCU-Funktionalität
  * Automatisches Generieren einer `DutyCycle`-Systemvariablen für das Onboard-Funkmodul sowie jedes weitere LAN-RF-Gateway zur direkten Überwachung der vorgeschriebenen Funkauslastung sowie automatische WebUI-Alarmierung, falls der DutyCycle-Wert über 98% steigt und damit ein vorübergehendes Aussetzen der Funkkommunikation bevorsteht.
  * Wöchentliche Konsistenzprüfung der Registrierung aller Homematic IP Geräte inkl. WebUI-Alarmierung bei erkannten Unstimmigkeiten (nicht im LXC-Container).
  * Wiederherstellung der zuletzt bekannten Systemzeit beim Systemstart, falls weder eine RTC noch eine NTP-Zeitquelle verfügbar ist.

### Verbesserte Sicherheitsfunktionen
  * WebUI und alle CCU-Dienste sind standardmäßig nur aus lokalen/privaten Netzen erreichbar. Zusätzlich prüft OpenCCU regelmäßig, ob die Zentrale (z. B. durch eine Port-Weiterleitung im Router) ungeschützt aus dem Internet erreichbar ist, und warnt in diesem Fall per WebUI-Alarmmeldung.
  * Die notwendigen Sicherheitszertifikate für die Nutzung einer verschlüsselten HTTPS-basierten Verbindung werden direkt innerhalb von OpenCCU generiert, statt diese Zertifikate auf unsicherem Wege über externe Server generieren zu lassen. Abgelaufene Zertifikate werden automatisch ersetzt.
  * HTTPS-Verbindungen sind ausschließlich mit aktuellen TLS-Versionen (ab TLS 1.2) möglich.
  * Auslieferung einer entsprechenden `robots.txt`-Datei, um etwaige Web-Crawler davon abzubringen, ein System mit in die Suche zu integrieren, falls dieses fälschlicherweise über das Internet verfügbar gemacht wurde.
  * Bei nicht mehr verfügbarem/freiem Arbeitsspeicher werden die notwendigen HomeMatic-Dienste als eine der letzten Dienste beendet, sodass zuerst etwaige speicherhungrige Addons beendet werden und die generelle Stabilität nicht gefährdet wird.
  * Durchführen automatischer nächtlicher Konfigurations-Backups, sobald ein USB-Stick mit ausreichend Speicherplatz angeschlossen ist.
  * Möglichkeit, die automatischen nächtlichen Konfigurations-Backups auf andere externe Geräte durchführen zu lassen (z. B. angebundenes NAS/NFS-Laufwerk).
  * Möglichkeit, manuelle Konfigurations-Backups mittels der SSH-Kommandozeile durchzuführen (`createBackup.sh`, `restoreBackup.sh`), siehe [Backup/Restore](Administration#backup--restore).

## Limitationen/Einschränkungen

* Keine webbasierte Konfigurations-/Setupmöglichkeit für die WLAN/Bluetooth-Anbindung (siehe [Experten-Features](Experten-Features#wlanwifi-nutzung)).
* Keine webbasierte Konfigurations-/Setupmöglichkeit für die Inbetriebnahme als reines LAN-Gateway (siehe [Experten-Features](Experten-Features#lan-gateway-betrieb)).
* Keine webbasierte Konfigurations-/Setupmöglichkeit für die Konfiguration der NUT-basierten USV-Anbindung (siehe [Experten-Features](Experten-Features#usv-clientserver-nut)).
* In den Container-Varianten (Docker/OCI, LXC, Kubernetes, Home Assistant) erfolgen Updates über die jeweilige Plattform und nicht über die WebUI. Netzwerkkonfiguration und die Kernel-Module für die Funkmodule werden durch das Host-System bereitgestellt.
* Bei Nutzung der Home Assistant App können `HmIP-HAP` bzw. `HmIPW-DRAP` nur zusammen mit der zusätzlichen App „OpenCCU HAP/DRAP-Helper“ verwendet werden.
* Die Logikschicht (ReGaHss) sowie der Homematic IP Dienst (HMIPServer) werden von eQ-3 nur als Binärdateien bereitgestellt. Fehler in diesen Komponenten können daher nur durch den Hersteller behoben werden.

## Lizenz / Haftung

_OpenCCU_ wird als vollwertiges Open-Source-Projekt entwickelt und steht unter der Apache-2.0-Lizenz zur Verfügung. Somit kann OpenCCU als freie Software von jedermann unentgeltlich bezogen und zeitlich unbegrenzt eingesetzt werden. Teile der in OpenCCU eingesetzten Software stehen jedoch selbst unter anderen Open-Source-Lizenzen (wie LGPL, GPL, BSD, etc.) zur Verfügung und werden somit auch unter den jeweiligen Lizenzbedingungen dieser zusätzlich mit ausgelieferten Software vertrieben. Des Weiteren werden die in OpenCCU enthaltenen HomeMatic-spezifischen Softwarekomponenten aus [OpenCCU-Base](https://github.com/OpenCCU/OpenCCU-Base) unter den Bedingungen der „Homematic Software License“ Version 2.0 (HMSL 2.0) ausgeliefert. Ausnahmen hiervon (z. B. WebUI unter Apache-2.0, Kernel-Module unter GPL-2.0, Bibliotheken unter LGPL-2.1) sind in der [Lizenzübersicht von OpenCCU-Base](https://github.com/OpenCCU/OpenCCU-Base/blob/master/licenses/licenses.md) aufgeführt.

```
Copyright 2015-2026 Jens Maus <mail@jens-maus.de> and Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

**Branding & Artwork:** Das OpenCCU-Logo und weitere Grafiken des Projekts unterliegen dem Urheberrecht der jeweiligen Autoren. Jede kommerzielle oder nicht-kommerzielle Wiederverwendung – insbesondere in weiterverteilten Binaries oder Forks – ist ohne vorherige schriftliche Genehmigung untersagt.

### Haftungsausschluss
OPENCCU WIRD OHNE JEDE AUSDRÜCKLICHE ODER IMPLIZIERTE GARANTIE BEREITGESTELLT, EINSCHLIEẞLICH DER GARANTIE ZUR BENUTZUNG FÜR DEN VORGESEHENEN ODER EINEM BESTIMMTEN ZWECK SOWIE JEGLICHER RECHTSVERLETZUNG, JEDOCH NICHT DARAUF BESCHRÄNKT. IN KEINEM FALL SIND DIE AUTOREN ODER COPYRIGHTINHABER FÜR JEGLICHEN SCHADEN ODER SONSTIGE ANSPRÜCHE HAFTBAR ZU MACHEN, OB INFOLGE DER ERFÜLLUNG EINES VERTRAGES, EINES DELIKTES ODER ANDERS IM ZUSAMMENHANG MIT DER SOFTWARE ODER SONSTIGER VERWENDUNG DER SOFTWARE ENTSTANDEN.

## Kommerzieller Vertrieb

Bei OpenCCU handelt es sich um ein freies Open-Source-Softwareprojekt, das entsprechend der Apache-2.0-Lizenz zwar eine kommerzielle Wiederverwendung bzw. Vermarktung rechtlich erlaubt. Es soll hier jedoch auch erwähnt werden, dass die inzwischen im Internet vielfach verfügbaren kommerziellen Angebote zum Kauf einer kompletten „OpenCCU-Zentrale“ in keiner Weise mit den Entwicklern von OpenCCU abgestimmt sind oder gar irgendwelche finanziellen Beteiligungen an den jeweiligen Verkäufen solcher vertriebenen Komplett-OpenCCU-Pakete existieren.

Des Weiteren schließen die OpenCCU-Entwickler (auch entsprechend der Apache-2.0-Lizenz) jegliche Haftung gegenüber dem Käufer solcher kommerziell vertriebener OpenCCU-Zentralen aus und behalten sich das Recht vor, etwaige Support/Hilfeanfragen mit dem Hinweis zu verweigern, dass bei diesen kommerziell erworbenen Zentralenlösungen keine Garantie für die korrekte Funktion gegeben werden kann, wenn nicht die offiziellen OpenCCU-Versionen selbstständig installiert wurden.
